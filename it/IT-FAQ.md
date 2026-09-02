# Domande frequenti

Risposte brevi alle cose che si chiedono più spesso, ognuna con il rimando alla pagina che la spiega per bene.

## Il REP nell'angolo è il tuo Rating

Sotto il tuo nome, in alto a destra in ogni schermata, l'app stampa **REP** e un numero di quattro cifre. Quel numero è il tuo Rating: il tuo livello sportivo, quello con cui ti misura una squadra. Non sono i tuoi punti reputazione. L'etichetta è nel posto sbagliato. Verrà corretta, e fino ad allora quell'angolo va letto come il tuo Rating.

I punti reputazione sono un altro numero. Partono da 0, restano a due o tre cifre per parecchio tempo e stanno in **Paddock** (dove vedi i sedili e chi li occupa) → **OPPORTUNITIES**, sotto l'intestazione **REPUTATION**. Dopo una gara, **Results** (i risultati) te li mette davanti tutti e due insieme, come una scheda **ELO** e una scheda **REP**, ciascuna con il suo prima, dopo e variazione. Quella coppia è la prova più rapida che si tratta di due cose diverse.

Sapere qual è quale decide come leggi un requisito. Un'offerta che mostra **REPUTATION REQUIRED** con un numero di quattro cifre sta chiedendo Rating, quindi confrontalo con l'angolo. Un sedile bloccato con **Requires Title reputation (REP 400)** sta chiedendo punti reputazione, quindi confrontalo con il pannello **REPUTATION**. Un'offerta che ne vuole 1400 mentre il pannello dice che ne hai 85 non è rotta: sono due scale diverse.

Nessuno dei due numeri apre categorie. Quello lo fa il tuo livello di carriera, e l'unica cosa che lo alza è l'XP. [Glossario](IT-Glossary) separa tutti e quattro e dice cosa muove ciascuno.

## Prima di installare

Ti servono Windows 10 o 11 a 64 bit e Automobilista 2 comprato su Steam e avviato almeno una volta, così che il gioco abbia creato la sua cartella utente. Linux, Proton e lo Steam Deck non sono supportati e non vengono provati. [Requisiti e compatibilità](IT-Requirements-And-Compatibility) spiega perché quella risposta è più netta di «tanto è solo un'app per Windows».

Non ti servono tutti i DLC. In **Tree** (l'albero delle categorie), 27 delle 102 schede portano l'etichetta viola **DLC** e le altre 75 categorie girano su contenuti che il gioco ti ha già dato. Un circuito mancante non annulla un appuntamento, lo sposta, e la scheda in **Race** (il calendario delle gare) lo dice con **⇄ swapped**; una categoria senza nessuna auto utilizzabile si blocca, invece, con **Requires DLC** e il nome del pacchetto. [DLC e contenuti mancanti](IT-DLC-And-Missing-Content)

I tre schermi sono supportati. Quello che ferma una postazione a tre schermi è quasi sempre la modalità video dietro, perché quelle configurazioni sono di solito lasciate a schermo intero e il passaggio **Display requirement** della procedura guidata al primo avvio non diventa verde finché non legge la modalità senza bordi. **Fix it for me** la imposta a gioco chiuso.

Ogni tanto gli antivirus reagiscono all'app, perché darti un modo carriera vuol dire agganciare uno strato al gioco mentre gira. Il download è firmato e ogni release pubblica un elenco di impronte SHA-256, così puoi verificare il file che hai prima di eseguirlo. Se decidi di fare un'eccezione, due cartelle coprono tutto quello che è dell'app: la cartella in cui hai installato e `%LOCALAPPDATA%\ZeroToApex`. [Installazione](IT-Installing) ha l'ordine completo da seguire, quarantena per prima. L'antivirus ha una sua schermata, **AMS2 bridge could not start**, quindi non è mai la causa di un timeout in avvio.

Tutto quello che fa la carriera è per un giocatore solo. La tua gara viene scritta dentro al Custom Race di Automobilista 2 e il risultato riletto da lì, quindi niente di tutto questo tocca le lobby online, e non è previsto nessun co-op né nessuna carriera condivisa. [Limiti noti](IT-Known-Limitations)

## Deve essere l'app ad avviare il gioco

Premi **Play**. L'app mette il suo file ponte nella tua cartella di Automobilista 2, avvia il gioco tramite Steam e resta in conversazione con lui. Avviare AMS2 per conto tuo, da Steam o da un collegamento, ti dà AMS2 puro senza mod: Windows legge quel file solo quando il gioco parte, quindi a un gioco già avviato non ci si può unire dopo. Non c'è nessuna impostazione che lo cambi, e il pulsante propone invece **Restart AMS2**. [Agganciarsi ad AMS2](IT-Linking-With-AMS2)

Due impostazioni dentro al gioco devono essere giuste. **Shared Memory** deve stare su **Project CARS 2** nelle opzioni di sistema del gioco, con un riavvio dopo: senza, il mod non vede mai la tua gara partire né finire, quindi non viene conteggiato niente. E AMS2 deve girare in modalità finestra senza bordi, perché l'app copre la finestra del gioco mentre gestisci la carriera e restituisce lo schermo quando guidi. La procedura guidata al primo avvio controlla tutte e due. [Impostazioni obbligatorie di AMS2](IT-Required-AMS2-Settings)

**AMS2 didn't start in time.** non è la fine del tentativo. L'app aspetta circa due minuti, e le cause abituali stanno dalla parte di Steam: un aggiornamento, una compilazione degli shader dopo una patch, un disco freddo, o la finestra di avvio di Steam rimasta aperta ad aspettare una risposta che nessuno le ha dato. Lascia l'app aperta: si collega da sola quando il gioco finalmente risponde.

**Connecting…** per un po' non vuol dire niente di per sé, perché AMS2 ci mette molto più di qualche secondo a raggiungere il suo menu principale, e in VR ancora di più. Consideralo un problema vero solo quando il gioco è fermo da un po' sul suo menu principale. L'unica causa che vale la pena conoscere è che il collegamento può tenerlo una copia sola del gioco: con due AMS2 aperti, non si collega nessuno dei due. [Risoluzione dei problemi](IT-Troubleshooting)

## La preparazione della gara

Mentre il mod scrive la tua gara, lascia stare mouse, tastiera e volante finché la copertura non si alza. Un tuo clic finisce nello stesso menu e la disfa. Poi leggi il badge invece di guardarlo di sfuggita.

| Badge | Cosa fare |
|---|---|
| **ALL SET** | Parti. Diversi valori non compaiono sulla schermata Custom Race finché la gara non carica, quindi non «correggere» niente. |
| **CHECK THE SETUP** | Una parte non è andata a segno, e la riga sotto nomina i gruppi. **CAR** o **TRACK** lì vuol dire che la gara non è quella che dice il tuo calendario. Torna indietro e riavvia. |
| **SHARED MEMORY OFF** | Questa gara non verrà conteggiata per niente. Sistema l'impostazione in AMS2 e riavvia il gioco prima di guidare. |

Tre cose fanno arrivare una preparazione a metà: un preset rimasto attivo nel gioco, che filtra l'elenco delle piste e scrive le proprie regole nella stessa schermata in cui scrive il mod; un'auto o un circuito che hai cambiato a mano nei menu del gioco fra un avvio e l'altro; e, in VR, una finestra desktop ridotta a icona o nascosta mentre il mod la sta pilotando. In un weekend multiclasse è normale che **RIVALS** risulti diverso: è il gioco a decidere come dividere le auto fra le classi.

Il numero che conta per capire quanto starai in pista è quello grande sotto **RACE LENGTH**, non l'intestazione dell'appuntamento: un appuntamento di sei ore al 25% è comunque un'ora e mezza. Accorciare una gara di calendario non ti costa niente, perché il premio è quello dell'appuntamento qualunque distanza tu percorra. Gli eventi speciali sono l'eccezione e lo dicono sotto ai pulsanti. Se il selettore è disattivato, cerca il lucchetto dorato nell'intestazione: **ASSESSMENT: ALL FIXED**, **TRYOUT: TEAM CAR** e una sostituzione accettata fissano la durata, mentre **SET BY CONTRACT** e **CHAMPIONSHIP LIVERY** no. [Meteo e formato di gara](IT-Weather-And-Race-Format) · [La schermata di pre-gara](IT-Pre-Race)

## Risultati che non arrivano e risultati che si leggono male

Tagliare il traguardo e uscire dalla gara sono due passaggi diversi, e l'app aspetta il secondo. Leggi il titolo sulla schermata d'attesa: **Race launched** vuol dire che la gara non è ancora registrata, **Race scored** vuol dire che il tuo risultato esiste e sta aspettando che tu esca dalla sessione e torni al menu principale del gioco.

Una gara che non è stata conteggiata proprio è quasi sempre **Shared Memory**. Prima della partenza il badge nel gioco avrebbe detto **SHARED MEMORY OFF**. L'altra causa è una gara che non è quella preparata dall'app: cambia la pista o la classe nei menu del gioco dopo che il mod ha scritto la tua gara e il risultato viene buttato via. Vale anche per la gara di taratura, ed è il motivo per cui può continuare a esserti richiesta dopo che l'hai già corsa.

Rientrare in garage è un ritiro, quindi prendi **DNF** invece del posto in cui stavi girando. Se hai finito prima, usa il **Simulate to end** del gioco prima di lasciare la sessione. Le penalità non vengono lette per niente: il mod guarda i contatti, i giri invalidati, le bandiere nere e i danni, quindi una penalità per eccesso di velocità ai box ti arriva solo attraverso la posizione con cui chiudi, e una penalità in tempo che il gioco aggiunge dopo la bandiera arriva troppo tardi per essere vista. [Leggere i tuoi risultati](IT-Reading-Your-Results) · [Limiti noti](IT-Known-Limitations)

**P0** e zero punti in un campionato a cui ti sei iscritto non è una stagione cancellata. **MY CHAMPIONSHIPS** stampa il tuo posto nella tabella della serie, e in quella tabella non ci sei finché non viene registrato un appuntamento. In **Times** (i tempi), un trattino in **GAP** vuol dire «qui non c'è un distacco affidabile» e mai «doppiato», e il registro tiene le tue ultime 80 gare. [Championships](IT-Championships) · [Tempi di gara](IT-Times)

## Soldi

Parti con 20.000 crediti. Restare senza soldi non chiude una carriera: il saldo non può scendere sotto zero, il pulsante di avvio diventa **Need · Cr N** e semplicemente non fa niente, e il premio assicurativo di stagione viene saltato invece che addebitato, per essere poi preso quando puoi coprirlo.

Un'auto non si può vendere. **Garage** (il tuo garage) segna tutto quello che possiedi come **◆ Collectible** e non c'è nessuna azione di vendita da nessuna parte. Le carte sponsor sono l'unica cosa che puoi riconvertire in crediti, al 40% di quello che ci hai messo dentro — e regalarne una a una squadra durante una trattativa la distrugge per niente, quindi se quello che ti serve è denaro vendi invece di regalare.

Il negozio degli sponsor non è una scheda. È un passaggio dopo **Results**, e si apre solo se chiudi nei primi tre della tua classe. Uno che hai lasciato lì ti aspetta: **Sponsors** porta **Shop pending from your last race — Open** finché non lo usi. [Il negozio degli sponsor](IT-Card-Shop) · [Carte sponsor](IT-Sponsor-Cards)

Due addebiti vengono confusi. La franchigia (**Deductible**) su **Results** è la tua quota sulle riparazioni di quel weekend, e cresce con quanto è stata presa male l'auto. Il premio assicurativo (**Insurance premium**) a fine stagione è quello annuale, addebitato una volta per ogni contratto che hai in mano quando cambia l'anno — compreso un sedile firmato nella finestra di mercato che non ha ancora corso nessun appuntamento, ed è il motivo per cui i danni possono sembrare addebitati su un'auto che non hai mai guidato.

Una serie che sembra non pagare niente di solito ha un problema di auto e non di montepremi. Le categorie d'epoca e i prototipi di vertice girano su montepremi sottili di proposito: correrci a noleggio può costare più di quanto renda vincere, e la stessa serie diventa redditizia con un'auto tua. Lo stesso conto va fatto prima di un evento speciale, dove il montepremi si riduce in proporzione alla durata che scegli e il noleggio no. [Soldi](IT-Money) · [Gli eventi speciali](IT-Special-Events)

## Contratti, offerte e calendario

Non c'è nessuna scheda Market. Le offerte sono in **Paddock** → **OPPORTUNITIES**, e ogni pulsante dell'app del tipo «vai a vedere le offerte» porta lì.

Due pulsanti dicono di candidarsi e fanno cose opposte. **Apply** su un sedile in **THE PADDOCK** ti iscrive alla contesa per quel sedile: non costa niente, non firma niente e si risolve a dicembre, ed è il motivo per cui puoi candidarti a un sedile di cui non soddisfi il requisito. **APPLY** dentro a un'offerta firma il contratto sul momento, ed è lo stesso pulsante che dice **ACCEPT CONTRACT** quando è la squadra a essersi fatta avanti. Un rifiuto viene sempre detto sullo schermo — **The signing window is closed**, **You can't cover this seat's buy-in**, **You need this championship's superlicense first** e gli altri. [Le offerte](IT-Offers) · [Trattare](IT-Negotiating)

Le squadre firmano solo fra il 1º settembre e la settimana delle decisioni del 15 dicembre, e dentro a quella finestra assumono per la stagione successiva. Firma a ottobre e finisci l'anno in corso nel sedile che hai già. Il tuo primo anno di carriera è l'eccezione: comincia in preseason con la finestra già aperta, e la sua settimana delle decisioni cade il 15 febbraio. Fuori dalla finestra **OPPORTUNITIES** è vuota di proposito e lo dice.

L'orologio si muove solo quando lo muovi tu, e non torna mai indietro. Correre un appuntamento porta la data a quell'appuntamento; tutto il resto passa da un salto che ti dice cosa perderai prima di muovere qualsiasi cosa. Un appuntamento saltato a cui eri iscritto è un DNF in classifica, e sotto contratto costa Rating e pesa contro di te alla fine dell'anno.

Rescindere un contratto chiude l'accordo, non l'iscrizione. Quegli appuntamenti restano sul tuo calendario fino al cambio d'anno, e saltarli scrive comunque un DNF. Ogni contratto ha il suo pulsante **Terminate contract** in **MY CONTRACTS**; non c'è nessun pulsante unico che li chiuda tutti. Due appuntamenti lo stesso giorno su circuiti diversi si accavallano, e uno dei due diventa un DNF qualunque tu corra: la finestra **Schedule conflict** lo dice prima che tu avvii. Sotto qualsiasi contratto firmato l'auto e la livrea sono della squadra, segnate **SET BY CONTRACT** nella schermata pre-gara. [Contratti](IT-Contracts) · [Il mercato piloti](IT-The-Driver-Market) · [L'orologio e il calendario](IT-The-Clock-And-The-Calendar)

## L'IA e lo schieramento attorno a te

**Career pace**, la scelta fra Easy / Normal / Hard che fai quando crei la carriera, scala di un quarto in più o in meno il denaro, il REP e l'XP che guadagni. L'IA non la tocca. È fissata per tutta la vita di quella carriera, e in **Settings** compare in sola lettura.

Il livello dell'IA è un blocco a parte in **Settings**, sulla scala da 70 a 120 di AMS2. **Medium** non scende mai sotto 80 perché 80 è il fondo della sua fascia; **Easy** è il preset che gira sotto, e **Adaptive** e **Fixed** arrivano entrambi a 70. Con un preset il numero viene dal livello della serie in cui entri, quindi una serie di basso livello resta gentile per quanto in alto vada la fascia: **Fixed** è la modalità che gira esattamente il numero che scrivi, ovunque. Niente del cambio d'anno alza nessuno di questi valori.

Su **Adaptive**, il numero grande sulla scheda è il tuo livello — la media fra le tue categorie più la tua **Manual trim** — mentre una gara gira sul numero di quella categoria, ed è il motivo per cui l'app e il gioco possono non essere d'accordo. Passa il puntatore sul numero e leggi **BY CATEGORY**.

L'aggressività su **Low** non disinnesca lo schieramento. Abbassa quanto tutti attaccano e difendono; il rivale scritto aggressivo resta l'auto più aggressiva in pista, e sopra **Medium** il gioco appiattisce tutti i piloti sullo stesso valore. Una gara ignora del tutto l'impostazione: un **Superlicense Test** (la prova che concede la superlicenza) gira sempre al massimo. [Difficoltà e IA adattiva](IT-Difficulty-And-Adaptive-AI)

I piloti in pista sono quelli che il gioco ha letto quando è partito. Quando una firma o un ritiro li rende obsoleti, l'app lo dice con **The grids on track are out of date** e un pulsante **Restart AMS2 now**. Se non riconosci proprio i nomi, la griglia è stata buttata via invece che lasciata vecchia, e il motivo abituale è un pacchetto di livree che ha rinominato le vernici a cui la griglia punta. I tuoi file Custom AI non vengono mai distrutti: la prima volta che tocca una classe il mod mette da parte il tuo file e lo conserva, e **Restore originals** te li restituisce tutti. Quel ripristino regge fino al prossimo avvio, perché **Play** riscrive le griglie. [Rivali e griglie](IT-Rivals-And-Grids)

## Contenuti, skin ed eventi

Un'auto che sparisce da **Garage** la prima volta che ti colleghi non è stata cancellata. Prima che AMS2 sia girato almeno una volta insieme all'app non viene filtrato niente; la prima lettura della tua installazione toglie quello che non puoi usare. **Settings** → **Content & DLC** → **Manage** nomina il pacchetto e dice quale dei tre motivi vale: **Not detected**, **Not in your Steam account**, oppure una riga che hai messo tu su **Off**. [Garage](IT-Garage) · [DLC e contenuti mancanti](IT-DLC-And-Missing-Content)

Un pacchetto di skin che non vuole mostrare **INSTALLED** viene giudicato sulle vernici che riesce a trovare nel tuo gioco, non sul file che hai copiato. Riavvia prima AMS2, perché il gioco legge le livree solo all'avvio. Avere 7-Zip installato conta solo per scompattare l'archivio, e quando manca l'app lo dice chiaramente. [Skins](IT-Skins) · [Livree e pacchetti di skin](IT-Skins-And-Liveries)

Gli eventi speciali seguono l'orologio del mondo reale e non la tua data di carriera, quindi far avanzare l'orologio non ne apre né ne chiude nessuno. È cliccabile solo una scheda **LIVE**; **NEEDS {PRODUCT}** vuol dire che l'evento gira su contenuti che non possiedi e si apre da solo quando li possiedi; un velo tratteggiato **SUPPORTER CONTENT** ti manda su Patreon invece che in gara. I crediti sono l'unico premio annunciato in anticipo: il montepremi in REP salta fuori su **Results**, e l'XP è piccolo di proposito, perché un evento viene conteggiato come una gara di livello base. [Gli eventi speciali](IT-Special-Events)

## Nel visore

Due interruttori vengono confusi. **Game launch mode** è quello che avvia il gioco in VR — **Flat** o **VR**, con la scelta del runtime accanto fra **SteamVR**, **Oculus VR** e **Choose in Steam**. **VR overlay panel** è un'altra cosa: il pannello sospeso che mostra l'app dentro al visore. Spegnere il pannello non ti impedisce di giocare in VR, e accenderlo non è quello che fa funzionare la VR.

Il pannello parte quando premi **Play**, non quando apri l'app, quindi l'ordine che funziona è premere **Play** e poi mettersi il visore mentre il gioco carica. Si apre nei menu e si ritira mentre guidi, e in pista non c'è niente che lo riporti indietro. **Choose in Steam** è la strada che serve alla compensazione delle pedane dinamiche, e non prepara niente nel visore, perché l'app non può sapere quale opzione hai cliccato nella finestra di Steam. [Giocare in VR](IT-Playing-In-VR) · [Navigare senza mouse](IT-Navigating-Without-A-Mouse) · [Risoluzione dei problemi in VR](IT-VR-Troubleshooting)

## Il salvataggio, gli aggiornamenti e come farsi aiutare

La tua carriera sta in `%LOCALAPPDATA%\ZeroToApex`, non dentro al salvataggio di AMS2, e gli aggiornamenti non la toccano mai. Puoi tenere tre carriere insieme, una per slot, ognuna con i suoi soldi, i suoi contratti e la sua difficoltà per categoria. Per farne una copia di sicurezza, chiudi il gioco e copia la sua cartella fuori dalla cartella dei salvataggi. [Dove vive il tuo salvataggio](IT-Where-Your-Save-Lives)

L'app controlla se c'è una nuova versione ogni volta che si apre. **Later** nasconde quel pannello fino alla prossima apertura dell'app, non è un rifiuto definitivo, e **Install now** scarica, installa e riavvia l'app al posto tuo. Dopo riavvia anche AMS2, così il gioco rilegge le griglie. [Versioni e aggiornamenti](IT-Versions-And-Updates)

Disinstallare lascia in pace le tue carriere, a meno che tu non spunti **Delete the application data** nella pagina di conferma del disinstallatore. Rimette al loro posto i tuoi file IA originali e toglie il file attraverso cui si carica; quello che di proposito non tocca è la cartella delle livree del gioco, perché quelle vernici sono contenuto di gioco e lì ci stanno anche i pacchetti di altre persone. [Aggiornare e disinstallare](IT-Updating-And-Uninstalling)

L'app è in inglese e in spagnolo, e si cambia con il pulsante **EN**/**ES** nella barra in alto. [Aiutare con la tua lingua](IT-Helping-With-Your-Language) parla di come aggiungerne un'altra.

Quando segnali qualcosa, i file da allegare sono quelli dietro a **Settings** → **Support** → **View log**, e la versione da indicare è in **Settings** → **Updates** alla riga **Current version:**. In quella cartella sono scritti ogni tentativo di avvio, ogni addebito, ogni cambio di difficoltà e ogni collegamento caduto. [Segnalare un problema](IT-Reporting-A-Bug)

## Se qualcosa non torna

- **«Vinco ogni gara senza guidare e i risultati sembrano finti»** - **Race simulation (debug)** è acceso. Cerca il pallino ambra **SIM** nella barra in alto; l'interruttore è in **Settings** → **App preferences**, con una copia nella schermata **Play**.
- **«Le schede sono sparite»** - si nascondono mentre una gara è avviata. **Back** ti riporta a **Hub** (la schermata iniziale), e tornano quando il risultato è arrivato.
- **«Sono bloccato sulla schermata delle mani lontane»** - non blocca mai: conta alla rovescia e lancia lei la gara, e **Continue** la salta. Quello che è bloccato sta dietro, nel gioco.
- **«Ho preso un DNF per una gara a cui non ho mai partecipato»** - eri iscritto. Un contratto ti iscrive all'intera stagione al momento della firma, e l'iscrizione sopravvive al contratto.
- **«Due gare a giorni di distanza e l'app le chiama accavallamento»** - un appuntamento occupa il suo weekend, non solo la sua data, e più grossa è la categoria più weekend si prende.
- **«Ho firmato due sedili nella stessa finestra e si accavallano tutto l'anno»** - il pallino di conflitto su un'offerta confronta solo con le stagioni a cui sei già iscritto, e un accordo firmato nella finestra non è iscritto finché non cambia l'anno. Leggi invece gli avvisi in **Race** e in **Championships**.
- **«Non riesco più a scegliere la livrea»** - un contratto fissa auto e vernice. L'intestazione pre-gara dice **SET BY CONTRACT**.
- **«La classifica mi conta due volte»** - le tabelle sono archiviate sotto il nome che riporta il gioco, non quello sulla tua scheda pilota, quindi un cambio di nome le divide finché il weekend di gara successivo non le riunisce.
- **«Ho la superlicenza e gli appuntamenti sono ancora bloccati»** - quel campionato è anche una griglia chiusa. La licenza apre le sue offerte; il sedile arriva comunque da un contratto. [Superlicenze](IT-Superlicenses)
- **«Un appuntamento del calendario rifiuta il clic»** - cerca sulla scheda **By invitation**, **Requires superlicense**, **Requires DLC** o **One race per day**.
- **«P4 è archiviata sotto P3»** - è corretto. Le classi prototipi contano all'indietro, quindi P4 è quella d'ingresso. Il livello leggilo dalla colonna in **Tree**.
- **«Tutte le auto nell'app sembrano uguali»** - le foto delle auto vengono costruite dalla tua copia del gioco e quel passaggio l'hai saltato. **Settings** → **Game assets** → **Regenerate**.
- **«C'è la safety car in ogni gara»** - **Safety car / Full Course Yellow** parte da **On** e impone la regola su tutto il calendario. **Off** la toglie.
- **«Le gomme non si consumano mai»** - **Tyre wear** è su **Off**, quindi sta girando la tua impostazione di Automobilista 2. Con **On**, una gara di distanza piena ha un consumo autentico.
- **«Dentro al gioco non compare niente: né copertura né badge»** - qualcosa sta avvolgendo il renderer del gioco, e Smooth Motion di NVIDIA è il caso noto. Il log di supporto lo nomina.
- **«L'app copre la finestra del gioco»** - è la modalità gestione, ed è il motivo per cui AMS2 deve girare in modalità senza bordi. Si sposta da sola quando parte una gara.
- **«L'app si chiude da sola senza finestra di errore»** - avvia una volta la versione attuale, lasciala chiudere e manda il log di panico dalla cartella dei log insieme alla segnalazione.

## Vedi anche

- [Glossario](IT-Glossary)
- [Risoluzione dei problemi](IT-Troubleshooting)
- [Limiti noti](IT-Known-Limitations)
- [La tua prima gara, dall'inizio alla fine](IT-Your-First-Race-Start-To-Finish)
- [Impostazioni obbligatorie di AMS2](IT-Required-AMS2-Settings)
- [Agganciarsi ad AMS2](IT-Linking-With-AMS2)
- [Leggere i tuoi risultati](IT-Reading-Your-Results)
- [Soldi](IT-Money)
- [Contratti](IT-Contracts)
- [Difficoltà e IA adattiva](IT-Difficulty-And-Adaptive-AI)
- [Dove vive il tuo salvataggio](IT-Where-Your-Save-Lives)
- [Segnalare un problema](IT-Reporting-A-Bug)

---

[English](FAQ) · [Español](ES-FAQ) · [Português](PT-FAQ) · **Italiano** · [Deutsch](DE-FAQ) · [Français](FR-FAQ) · [Русский](RU-FAQ) · [한국어](KO-FAQ)

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
