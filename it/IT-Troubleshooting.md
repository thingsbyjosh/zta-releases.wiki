# Risoluzione dei problemi

I problemi che la gente segnala davvero, che cosa sono e cosa farci. Dove un'altra pagina copre un argomento per intero, questa lo nomina e ti ci manda.

## Comincia dal log

**Settings** (le impostazioni) → **Support** → **View log** apre `%LOCALAPPDATA%\ZeroToApex\logs`. Lì dentro stanno due file, `zta_support.log` e `zta_engine.log`, e una segnalazione li vuole tutti e due.

C'è dentro tutto: ogni tentativo di avvio, ogni cartella trovata o mancante alla partenza, ogni gara registrata, ogni acquisto, ogni cambio di difficoltà e ogni comando mandato dall'app che il gioco ha rifiutato, con il motivo scritto per esteso. Una riga viene aggiunta quando apri la gara di taratura, il negozio delle carte, la schermata pre-gara di un evento, la creazione del pilota, una trattativa, i tuoi risultati o il cambio di stagione, così un problema si può collocare nel percorso. Ci finiscono anche gli errori interni all'app, fino a trenta per sessione, e oltre quella soglia il log dice che ha smesso di registrarli. Una foto che non si carica lascia il percorso esatto che ha fallito.

Leggilo prima di scrivere qualsiasi cosa. Diversi problemi ci dicono da soli come si risolvono, in parole semplici: quale pacchetto di livree ti ha buttato via la griglia, quale programma è appoggiato sul renderer del gioco, quali impostazioni di gara non sono andate a segno. Metà di questa pagina finisce con «leggi il log» perché il log conosce cause che lo schermo non può mostrare. [Segnalare un problema](IT-Reporting-A-Bug) spiega cos'altro mandare.

Segnati il percorso della cartella. È quello che conta nei giorni in cui l'app non arriva nemmeno al punto di aprire **Settings**.

## L'app in sé

**Something went wrong** (qualcosa è andato storto) — *l'app ha incontrato un errore imprevisto. È stato registrato nel log di supporto (Settings, sezione Support). Di solito basta riavviare.* — con un pulsante **Restart the app**. Quella è una schermata che non è riuscita a disegnarsi, intercettata perché l'app non diventi invece bianca e muta. In caso di errore molto precoce il testo compare in inglese anche con l'app impostata in spagnolo.

Un'app che **si chiude da sola senza nessuna finestra di errore**, sempre nello stesso punto, è tutt'altra bestia, e viene segnalata soprattutto nella creazione del pilota. Quella non è risolta. Quello che è risolto è il silenzio: quando la parte nativa dell'app muore scrive tutto il dettaglio tecnico in `app_panic.log`, nella cartella dei log, e lascia un rimando nel log di supporto mentre cade. Se ti capita, avvia una volta la versione attuale, lasciala chiudere e mandaci quel file. È tutta l'indagine.

La finestra si riapre dove l'avevi lasciata, sul monitor su cui l'avevi lasciata, della dimensione che avevi lasciato, e ripiega su un monitor collegato se quello non c'è più. Quindi un'app che «non si è aperta» ogni tanto è un'app che si è aperta su uno schermo che non stavi guardando.

## Entrare nel gioco

Il collegamento lo fa **Play** e nient'altro. [Agganciarsi ad AMS2](IT-Linking-With-AMS2) ha la sequenza completa. Questi sono i cinque modi in cui va storta.

**AMS2 didn't start in time.** (AMS2 non è partito in tempo). L'app aspetta il gioco per circa due minuti. L'antivirus non è la causa di questo caso: l'antivirus ti dà un pannello diverso, più sotto. Le cause sono Steam che si aggiorna, una ricompilazione degli shader dopo una patch di AMS2, un disco freddo e lento, oppure la finestra di avvio di Steam rimasta aperta ad aspettare una risposta. E il messaggio non è nemmeno la fine del tentativo: l'app continua ad ascoltare, quindi se il gioco sta ancora caricando, lascia stare e l'app si apre da sola quando il gioco risponde.

**Resta su Connecting…, oppure dice che non è collegata.** Il collegamento è una conversazione, e può essere lenta, rifiutata o già occupata. Lenta è il caso comune. **AMS2 is running but not linked to the app. Press Link to attach.** (AMS2 è in esecuzione ma non collegato all'app) compare dopo qualche secondo senza risposta, e Automobilista 2 ci mette molto di più a raggiungere il suo menu principale, quindi vedere quel messaggio sopra alle schermate di caricamento del gioco non vuol dire che ci sia qualcosa che non va. In VR il motore può metterci una quindicina di secondi in più ancora. Lascialo stare: l'app viene avanti nel momento in cui il gioco risponde, e si ricollega da sola se il collegamento cade più tardi. Consideralo un problema vero solo quando AMS2 è fermo da un po' sul suo menu principale.

Il rifiuto ha una causa che vale la pena conoscere: il collegamento può tenerlo una sola copia del gioco. Un secondo Automobilista 2 già avviato con il mod lo occupa, e il nuovo non ha nessuno con cui parlare. Chiudi tutte le copie e premi **Play** una volta sola. Riaprire o ricaricare l'app, al contrario, è sicuro — la connessione nuova sostituisce quella vecchia invece di mettersi in coda — e ogni connessione viene scritta nel log di supporto nel momento in cui viene fatta.

**AMS2 bridge could not start.** (il ponte verso AMS2 non è partito). Il software di sicurezza ha preso i file del mod. Il pannello elenca tre passaggi in ordine: **Open Windows Security > Virus & threat protection > Protection history and check whether Zero to Apex was quarantined.** (apri Sicurezza di Windows e guarda nella cronologia protezione se Zero to Apex è stato messo in quarantena), **Reinstall only from the official GitHub release, then verify the release SHA-256.** (reinstalla solo dalla release ufficiale su GitHub e verifica lo SHA-256) e **If it was blocked, submit the file to your security provider as a false positive.** (se è stato bloccato, segnala il file al tuo fornitore come falso positivo). La riga sopra a quei passaggi dice cosa mancava — **The required Zero to Apex DLL is missing.**, **The Zero to Apex DLL is invalid or damaged.**, **Windows denied access while the AMS2 bridge was starting.** e altre dieci. Copia quella riga nella tua segnalazione: è la differenza fra un file cancellato e un problema di permessi. Le esclusioni sono nella sezione seguente.

**AMS2 version not supported.** (versione di AMS2 non supportata). Il gioco si è aggiornato e il mod non è ancora arrivato. Di solito la risposta è **Check for a mod update**. **Continue anyway (at your own risk)** gioca lo stesso, e se il mod non riesce ad agganciarsi a quella build ti ritrovi nell'app con **Safe mode: this AMS2 build is not supported; game actions are disabled.** (modalità sicura: azioni sul gioco disattivate).

**Con tre schermi non si collega niente.** I tre schermi sono supportati. Quando il mod attraversa i menu del gioco misura la fascia in cui il gioco disegna davvero il suo menu, quindi bande nere laterali e proporzioni insolite sono gestite, e quello che ha misurato se lo ricorda per la volta dopo. Quello che frega le postazioni a tre schermi è l'impostazione che ci sta dietro: di solito sono lasciate in una modalità a schermo intero, e il passaggio **Display requirement** della procedura guidata non diventa verde finché non legge la modalità senza bordi. **Fix it for me** la imposta a gioco chiuso, tenendo prima una copia della tua configurazione video. Vedi [Impostazioni obbligatorie di AMS2](IT-Required-AMS2-Settings).

## Antivirus: è sicuro, e cosa devo escludere

Due cose di quest'app invitano una segnalazione, e nessuna delle due è un verdetto su cosa ci sia dentro. I suoi file sono nuovi di zecca a ogni release e quasi nessuno li ha ancora eseguiti, il che basta da solo per uno scanner che assegna punteggi in base alla reputazione. E per entrare nel gioco mette un file chiamato `dinput8.dll` nella tua cartella di Automobilista 2 prima di avviare: una cartella di mod che scrive in una cartella di gioco, cioè esattamente la forma che uno scanner è fatto per notare. Anche i verdetti si muovono senza che nessuno tocchi il codice, quindi una versione risultata pulita può essere segnalata un mese dopo da un motore e da nessun altro.

Controlla prima di escludere. Leggi la **Cronologia protezione** in Sicurezza di Windows per vedere cosa è stato preso e con che nome, poi confronta lo SHA-256 dell'installatore con l'elenco pubblicato insieme a quella release. Se l'impronta non corrisponde, cancellalo e riscaricalo dalla pagina ufficiale delle release: è quello il controllo che ti dice che nessuno ha sostituito il file per strada. Se corrisponde, segnala il rilevamento al tuo fornitore come falso positivo e mandaci il testo esatto e il nome del motore.

Solo a quel punto vale la pena fare un'eccezione, e tre cartelle coprono tutto quello che l'app tocca:

| Cartella | Cosa c'è dentro |
|---|---|
| La cartella in cui hai installato l'app | L'app e i file che porta con sé |
| `%LOCALAPPDATA%\ZeroToApex` | Le tue carriere, le impostazioni, le immagini generate e i log |
| La tua cartella di Automobilista 2 | L'unico file in più che sta lì mentre giochi, e le griglie dell'IA |

Escludi quelle cartelle, non un disco intero. Ripristina quello che è già in quarantena prima di avviare, perché un file messo in quarantena e poi ripristinato solo in parte è la causa abituale dell'errore sullo strumento di estrazione danneggiato, qui sotto. [Installazione](IT-Installing) ha il resto.

## Il passaggio delle immagini al primo avvio

**Generation failed:** (generazione non riuscita) con un motivo dopo. Tre di quei motivi hanno un nome, e ognuno vuole la sua soluzione.

| Cosa dice | Cosa fare |
|---|---|
| **The extraction tool needs the .NET Runtime for 64-bit Windows** | Installa il .NET Runtime, scegliendo la versione x64, poi premi **Retry**. |
| **Not enough temporary disk space (~10 GB needed during generation).** | Libera spazio sul disco su cui Windows tiene i file temporanei, di solito il disco di Windows e non quello con il gioco. |
| **The extraction tool that ships with the app (PCarsTools.exe) is damaged, so it cannot start.** | Reinstalla e autorizza la cartella di installazione nel tuo antivirus. Lo fanno un'installazione interrotta o un file messo in quarantena. |

Niente di tutto questo è fatale. Puoi saltare il passaggio e giocare con foto segnaposto, e **Settings** → **Game assets** → **Regenerate** fa il lavoro più tardi. Tiene quello che c'è già e crea solo quello che manca, quindi un secondo tentativo non sono altri tre-sei minuti.

## Mentre la gara viene preparata

Premere **Race** o **Rent** consegna il gioco al mod per qualche secondo. **Hands off for a few seconds** (mani lontane per qualche secondo) spiega perché: *stiamo per attraversare i menu di Automobilista 2 e scrivere la tua gara dentro a Custom Race. Mentre succede, il gioco non distingue i nostri clic dai tuoi: lasciaci qualche secondo.* Chiede anche le due cose che rovinano davvero una preparazione: *non toccare mouse, tastiera o volante finché non vedi ALL SET sullo schermo. Un tuo clic finisce nello stesso menu e disfa quello che abbiamo appena scritto.* e *non fare nemmeno Alt+Tab a mano. L'app si sposta da sola e torna quando la gara è finita.*

Quell'avviso ha un conto alla rovescia e un pulsante **Continue**, e quando il conto finisce lancia la gara da solo. **Non blocca mai.** Quindi, se sei lì a guardarlo, l'avvio è già partito e quello che è bloccato sta dietro, nel gioco: controlla che AMS2 stia davvero girando, poi leggi i due paragrafi che seguono. **Don't show this again** spegne l'avviso per sempre e **Settings** → **Pre-race reminder** lo riaccende.

**Setting up your race…** (stiamo preparando la tua gara) è la copertura che il mod disegna dentro al gioco mentre scrive. Un tempo poteva restare lì a lungo — qualche secondo su una macchina con memoria abbondante, minuti su una tirata — perché il mod cercava in tutta la memoria del gioco i contenitori in cui stanno le tue impostazioni, proprio sul thread con cui il gioco deve continuare a disegnare. Sotto, intanto, andava avanti tutto: le impostazioni venivano applicate e la gara partiva, semplicemente non lo vedevi. Quella ricerca non c'è più: il mod si fa dare quei contenitori dal gioco mentre costruisce ogni gara. Su una versione più vecchia, **Low RAM (experimental)** in fondo alla schermata **Play** è lo stesso rimedio e vale dal prossimo avvio: *attivalo se AMS2 si blocca a lungo (e la sua RAM schizza) quando premi Race.*

Quando la copertura si alza, il badge sopra ti dice com'è andata. Leggilo, non guardarlo di sfuggita.

| Badge | Cosa vuol dire |
|---|---|
| **ALL SET** | *La gara è configurata. Una parte non si vedrà qui finché la gara non carica, quindi non preoccuparti se qualcosa sembra sbagliato: lascia stare e premi Start.* Prendilo alla lettera. Diversi valori non compaiono sulla schermata Custom Race finché la gara non carica, e «correggerli» a mano è il modo in cui una bella gara diventa una brutta gara. |
| **CHECK THE SETUP** | *Non siamo riusciti ad applicare tutto. Controlla questo prima di premere Start:* seguito dai gruppi che non sono andati a segno — **RACE**, **RIVALS**, **AI DIFFICULTY**, **WEATHER**, **START TIME**, **START**, **PIT RULES**, **PRACTICE / QUALI**, **CAR**, **TRACK**. **CAR** o **TRACK** in quella riga vuol dire che la gara non è quella che dice il tuo calendario, ed è il caso in cui conviene tornare indietro. |
| **SHARED MEMORY OFF** | *Questa gara NON verrà conteggiata: il mod non può vederla partire né finire.* Batte gli altri due, perché è l'unico che rende inutile l'intera gara. La soluzione arriva insieme: *AMS2 > Options > System > Shared Memory = "Project CARS 2", poi riavvia il gioco*. |

Ci sono tre cose che fanno arrivare le impostazioni solo a metà, e tutte e tre sembrano un cattivo comportamento del mod.

**Un preset attivo nel gioco.** Un preset filtra l'elenco delle piste e scrive le proprie regole nella stessa schermata Custom Race in cui scrive il mod. Con uno attivo, l'elenco delle località è corto e sotto alla foto della pista compaiono due pulsanti in più. Disattiva il filtro dei preset prima di avviare dall'app. È la prima cosa da controllare quando una gara si presenta con una regola o un circuito che non hai scelto, e si somma a qualsiasi campo lasciato su **Inherited** in **Settings** → **Race setup**, che per progetto lascia quello che c'era in Custom Race, avanzi dei preset compresi.

**Cambiare le cose a mano nel gioco fra un avvio e l'altro.** Se hai scelto un'altra auto o un altro circuito per conto tuo, o hai aperto l'editor degli avversari, la preparazione automatica successiva poteva finire per scrivere in un posto che il gioco non legge mai: tutti i controlli verdi, la schermata che continuava a mostrare le tue scelte manuali e la combinazione sbagliata che caricava. Adesso il mod si accorge che c'è stato un cambio manuale e prende la strada lunga invece della scorciatoia. Anche uscire dalla schermata di gara e riapplicare la stessa gara produceva un falso **CHECK THE SETUP**: anche quello non c'è più.

**Un avvio in VR con la finestra desktop fuori vista.** Il mod pilota la finestra desktop del gioco. Ridotta a icona, nascosta o mai disegnata, le scritture arrivano a metà. Tieni il mirror di AMS2 sullo schermo mentre va la preparazione. [Risoluzione dei problemi in VR](IT-VR-Troubleshooting) ha il resto.

Un avviso, poi, non è affatto un avviso: in un weekend multiclasse è il gioco a decidere come dividere gli avversari fra le classi, quindi è normale che **RIVALS** risulti diverso. Il log lo dice con una riga tranquilla invece di suonare l'allarme.

## Micro-scatti, blocchi e frame

Una finestra di AMS2 bloccata mentre l'app lavora dietro è la ricerca in memoria di cui sopra. È quella grossa, ed è risolta.

I micro-scatti ciclici *mentre l'app è aperta*, che spariscono appena non lo è, hanno avuto tre cause distinte e sono chiuse tutte e tre. La bacheca del mercato veniva ricostruita da zero ogni volta che l'app aggiornava il proprio stato — circa una volta e mezza al secondo, sul thread del gioco, per un'intera gara — solo per contare un pallino. La navigazione automatica dei menu continuava a cercare di raggiungere la schermata Custom Race a gara già avviata. E un aggancio che non riusciva a installarsi veniva ritentato dentro al ciclo di rendering del gioco, cosa che poteva dimezzare di netto il frame rate.

In VR la causa di solito è il pannello nel visore. Con il pannello ritirato, l'app continuava a essere catturata e copiata fotogramma dopo fotogramma per nessuno; su Oculus, una cattura che non riusciva a partire veniva ritentata ogni secondo sul thread di rendering del visore; e una copia vecchia dei dati condivisi del gioco lasciava il pannello aperto per tutta la gara, mandando in giro una finestra che nessuno poteva vedere. Sono risolte tutte e tre, e adesso il pannello segue la verità: via quando parte la sessione, di nuovo lì quando torni al menu.

I micro-scatti che arrivano insieme ad **altri programmi per il sim racing** sono un problema diverso, e la porta d'ingresso è il log. Tutto ciò che avvolge il renderer del gioco — overlay di cattura e streaming, Smooth Motion di NVIDIA, override della NVIDIA App — è in concorrenza con il pannello che il mod disegna dentro al gioco. Quando all'avvio il mod trova quell'involucro, scrive la soluzione nel log di supporto per nome, fino all'interruttore preciso: *NVIDIA App > Graphics > Automobilista 2 > Smooth Motion OFF, poi riavvia il gioco*. Lo stesso involucro è anche quello che fa sì che la copertura di caricamento e il badge non compaiano proprio, quindi una gara che sembra prepararsi da sola senza copertura e senza badge è lo stesso ritrovamento.

Se semplicemente la tua macchina non riesce a muovere una griglia intera, non è un difetto e c'è un'impostazione apposta: **Settings** → **Performance** → **Most cars on track**, con **No limit**, **32**, **24**, **20** e **16**. *Le griglie più grandi vengono ridotte a questo numero. Quelle più piccole restano come sono, e un weekend multiclasse divide il limite fra le sue classi.* Vale dal prossimo avvio, e la riga ambra dopo il cambio lo dice: **New limit saved. AMS2 reads it when it starts — if the game is open right now, restart it to race with this limit.** (nuovo limite salvato: se il gioco è aperto adesso, riavvialo per correre con questo limite).

## La gara non è stata conteggiata

Quasi tutti questi casi si spiegano con due regole.

**Una gara viene registrata attraverso Shared Memory.** Con quella disattivata il mod non vede mai la sessione partire né te tagliare il traguardo, quindi non c'è nessun risultato, nessun premio in denaro, nessun XP e nessun punto di campionato. L'hai guidata lo stesso; semplicemente non esiste. L'app lo dice con un banner arancione, **Shared Memory disabled in AMS2** — *senza di essa il mod non può leggere i risultati né registrare le tue gare. Attivala in AMS2: Options → System → Shared Memory = "Project CARS 2", poi riavvia il gioco.* — e il gioco lo dice nel badge prima che tu prema Start. Vedi [Impostazioni obbligatorie di AMS2](IT-Required-AMS2-Settings).

**I risultati aspettano che tu esca dalla gara.** Tagliare il traguardo non apre **Results**; uscire dalla sessione sì. Mentre guidi, l'app mostra **Race launched** con **Waiting for the race to finish…**. Torna al menu principale di AMS2 e l'app viene avanti con il tuo risultato. Due cose saltano quell'attesa: una gara simulata, che non ha nessuna sessione da lasciare, e un gioco che ha smesso di rispondere, nel qual caso l'app gli concede qualche secondo e apre comunque il risultato invece di chiederti di uscire da una gara che non esiste più.

**La gara che finisce dev'essere la gara che è partita.** Il mod confronta il circuito e la classe della sessione che sta finendo con quelli che aveva scritto. Se hai cambiato l'uno o l'altra nei menu del gioco dopo la preparazione, quella è un'altra gara, e di proposito non viene conteggiata: nessun risultato, nessun appuntamento consumato, niente scritto nella tua carriera. Quando succede, il log dice entrambi i lati della discordanza.

C'è poi un guasto più raro che vale la pena nominare, perché è quello che ha prodotto la segnalazione «mi capita ogni tanto»: il gioco riavvia un contatore interno quando cambia sessione, e il mod usava quel contatore per capire se aveva intercettato un fotogramma scritto a metà. Se finivi dalla parte sbagliata di quel riavvio, ogni singola lettura veniva rifiutata, in silenzio, per tutto il resto della gara: una gara vinta e niente registrato. È risolto.

**La gara di taratura continua a essere richiesta.** Il suo requisito si sblocca quando la gara viene registrata, quindi vale tutto quello scritto sopra. In più, il leader deve tagliare il traguardo. [La gara di calibrazione](IT-The-Calibration-Race) ha il dettaglio.

**Il risultato è uscito sbagliato dopo che sei rientrato ai box.** Ritirarsi in garage è un ritiro: AMS2 ti segna ritirato, il mod registra un **DNF** e non prendi punti invece della posizione in cui stavi girando. Se hai finito prima e vuoi che la gara si chiuda onestamente, usa il **Simulate to end** del gioco prima di lasciare la sessione: è a questo che serve il suggerimento in caricamento *hai finito prima? Premi «Simulate to end» per chiudere la gara*. Se te ne vai mentre la gara è ancora in corso, il mod chiude a partire dall'immagine che aveva in mano, e quell'immagine la aggiorna fino al momento in cui esci, quindi quello che viene scritto è l'ultima classifica che ha visto e non l'istante in cui sei sceso dall'auto. Una stranezza collegata è risolta: al traguardo AMS2 sposta la telecamera su un'altra auto, e il risultato poteva essere letto da chiunque la telecamera avesse inquadrato — la posizione di un altro, il giro veloce di un altro, un DNF che non era tuo. Adesso la tua riga viene trovata dal tuo nome. [Leggere i tuoi risultati](IT-Reading-Your-Results) spiega cosa la chiusura può e non può vedere.

**Vinci tutto senza guidare.** È **Race simulation (debug)** che fa esattamente quello che dice: *le gare non partono nel gioco; il mod genera il risultato (per lo più podi, può fallire) per provare la progressione della carriera.* Cerca **Race simulation: ON** nella schermata **Play** oppure il pallino **SIM**; lo stesso interruttore è in **Settings**. Spegnilo e la gara successiva parte per davvero.

## Numeri che si leggono male

**Il REP in alto a destra non è la tua reputazione.** Sotto il tuo nome l'app stampa l'etichetta **REP** seguita da un numero di quattro cifre, e quel numero è il tuo **Rating**. L'etichetta è nel posto sbagliato. Verrà corretta; fino ad allora leggi quell'angolo come il tuo Rating. I punti reputazione sono il numero di due o tre cifre in **Market** (il mercato piloti), sotto **REPUTATION**. Lo stesso errore di etichetta è su ogni offerta, dove **REPUTATION REQUIRED** è una cifra sulla scala del Rating: confrontala con l'angolo, non con il pannello **REPUTATION**. [Glossario](IT-Glossary) mette i due numeri uno accanto all'altro.

**P0 e zero punti in un campionato a cui sei iscritto.** Non è una stagione cancellata. **MY CHAMPIONSHIPS** stampa il tuo posto nella tabella della serie, e in quella tabella non ci sei finché non viene registrato un appuntamento, quindi una serie a cui ti sei iscritto ma in cui non hai ancora corso si legge come uno zero. Si riempie con il tuo primo appuntamento registrato; se ne hai corso uno e continua a segnare zero, quell'appuntamento non è stato registrato ed è la sezione precedente il posto in cui guardare. Tutte le tabelle vengono azzerate al cambio d'anno per progetto: il piazzamento della stagione passata è archiviato, non perso.

**Danni addebitati su un'auto che non hai mai corso.** Sono due cose diverse a farlo, e [Soldi](IT-Money) le separa. Il premio assicurativo (**Insurance premium**) a fine stagione viene addebitato per ogni contratto che hai in mano quando cambia l'anno, compreso uno firmato nella finestra di mercato per una stagione non ancora iniziata, quindi può arrivare prima del primo appuntamento di quel sedile. I danni di un tentativo che hai riavviato sono un'altra faccenda e non vengono più addebitati: il conto delle riparazioni si misura da una base nuova presa a ogni partenza, quindi viene fatturata solo la gara che conta e un'ultima manche pulita conta come pulita.

**Ogni gara è più lunga del serbatoio.** Quello era un difetto vero: il moltiplicatore si misurava su un metro fisso invece che sulla gara che stavi davvero facendo, quindi una gara di quattordici giri chiedeva carburante per ventuno. Adesso segue solo la distanza che hai scelto e non può mai chiedere più di un serbatoio.

**La gara di taratura ha carburante per un giro.** Stesso difetto, stessa soluzione. La taratura è una gara corta fissa che copre sempre tutta la sua distanza, quindi per lei non viene scalato niente. Se lo vedi ancora, metti **Fuel usage** su **Off** in **Settings** → **Race setup** → **Auto race multipliers**.

**Le gomme non si consumano mai.** Con **Tyre wear** su **On**, *la distanza piena resta a x1 e quelle più corte salgono fino a x5*, così una gara di distanza piena ha un consumo autentico e una corta viene alzata per pareggiare. Gomme verdi per tutta la gara vuol dire che l'interruttore è su **Off** e sta girando la tua impostazione di Automobilista 2. In ogni caso la tua impostazione globale viene rimessa a posto dopo ogni gara. [Meteo e formato di gara](IT-Weather-And-Race-Format) ha la riga di anteprima che ti dice entrambi gli assi prima di avviare.

## La griglia in pista

Automobilista 2 attacca ogni pilota IA a un'auto tramite il nome della livrea. Se quel nome non corrisponde a una livrea davvero installata, il gioco butta via l'intera iscrizione di quell'auto e ci mette un pilota suo con abilità predefinite: nessun errore, nessun avviso, e tutto quello che noti è che l'IA si comporta in modo strano e i nomi sono sconosciuti. Il mod confronta la griglia reale con quella che ha scritto, a ogni gara, e scrive causa e soluzione nel log di supporto quando fra le auto che può giudicare sono troppo poche quelle nostre. Resta zitto con una griglia corta o con un singolo riempitivo generico, che sono situazioni normali.

| Sintomo | Che cos'è |
|---|---|
| I nomi in gara non sono quelli che mostra l'app | Il gioco sta correndo con la griglia che ha letto all'avvio. AMS2 legge le griglie solo quando parte. Il banner **The grids on track are out of date** (le griglie in pista non sono aggiornate) offre **Restart AMS2 now** e lo fa per te. |
| Tutto lo schieramento è fatto di piloti anonimi del gioco | La griglia è stata scartata. Di solito un pacchetto di livree che ha rinominato le vernici a cui punta la nostra griglia. Rimuovilo o disattivalo, oppure rigenera le griglie da **Settings**, poi riavvia il gioco. Il log elenca i piloti che non ha riconosciuto. |
| Succede solo su certi circuiti — Monza, Le Mans, gli ovali | Quelle piste usano un kit aerodinamico diverso e il gioco cerca la griglia sotto un altro nome di classe. È un ritrovamento diverso dal precedente e il log lo dice chiaro, perché mandarti a disinstallare skin che non c'entravano niente era l'errore di prima. La griglia viene scritta per ogni variante che conosciamo; se una sfugge, il log stampa il nome della classe da segnalare. |
| Lo stesso pilota compare due volte, con un numero dopo il nome | Una classe che la carriera non corre mai non ha nessun campo di campionato dietro, quindi la sua griglia ripete un cast ristretto sulle livree e li numera per tenere i nomi distinti. In una classe da carriera ogni persona compare una volta sola, e la classifica assegna punti a un pilota una volta per appuntamento, il suo miglior risultato, per quante volte una griglia lo elenchi. |
| Un rivale mostra un identificatore al posto del nome — un prefisso corto e un numero lungo | Un pilota inventato dal mondo a un cambio di stagione il cui nome non è riuscito a formarsi, quindi salta fuori dalla tua seconda stagione in poi. Vale la pena segnalarlo indicando stagione e serie. |

[Rivali e griglie](IT-Rivals-And-Grids) spiega da dove viene ogni campo e perché la dimensione della griglia è fissata.

## Pulsanti che non fanno niente

**Il pulsante per accettare un'offerta.** La firma passa da una serie di controlli e quello che rifiuta viene detto sullo schermo: **You already have a contract with this series for that season**, **Your exclusive contract blocks signing for that season**, **You can't cover this seat's buy-in**, **You need this championship's superlicense first**, **The signing window is closed**, **This offer is no longer available**, **The deal fell through — refresh the market and try again**, **Could not complete the action — refresh and try again**. Gli ultimi due sono quelli senza una causa unica: torna in **Market** e riapri l'offerta. Vedi [Le offerte](IT-Offers) e [La schermata Market](IT-Market).

**Annullare un contratto fra tanti.** Non c'è nessun pulsante unico che li chiuda tutti, ed è voluto. Ogni scheda contratto ha il suo **Terminate contract**, in **Paddock** (dove vedi i sedili e chi li occupa) → **MY CONTRACTS**. Se manca l'intera scheda, l'intestazione dice **DECISION WEEK** e la scheda torna quando quella settimana finisce. Vedi [Contratti](IT-Contracts).

**Appuntamenti del calendario che rifiutano il clic.** Quattordici campionati — Formula One, WEC, IMSA GTP, Indycar e le griglie ufficiali GT e prototipi dell'epoca — sono griglie chiuse in cui non puoi entrare da solo, e il calendario prima li disegnava come disponibili e poi rifiutava in silenzio. Adesso dicono **By invitation** (a invito), con la via d'ingresso: *griglia chiusa: le squadre assumono dal mercato. Firma un contratto per correre qui.* Gli appuntamenti da ricordo d'epoca di quelle stesse classi erano finiti in quella rete per sbaglio e sono di nuovo aperti, perché il biglietto d'ingresso di un ricordo è l'auto, non un contratto. Un appuntamento può anche portare **Requires superlicense**, **Requires DLC** oppure **One race per day**.

**Eventi speciali in cui non riesci a entrare.** La scheda di un evento è cliccabile solo mentre è in corso, giocabile e con i contenuti installati. Le schede di eventi futuri e conclusi non sono cliccabili di proposito e il pallino sopra dice quale dei due casi è. **NEEDS {product}** o **MISSING CONTENT** vuol dire che l'evento gira su una pista o una classe che non possiedi, e quando la possiedi l'evento si apre da solo. Un evento riservato ai sostenitori è cliccabile e ti porta su Patreon. Uno che non si riesce a costruire ti dà **Couldn't set this event up**. Vedi [Gli eventi speciali](IT-Special-Events).

**Il pulsante Open event di una mail di invito che non faceva niente.** Quello era reale. Il pulsante cercava l'evento nell'elenco caricato all'avvio, e quell'elenco veniva letto una volta sola, mentre la copia aggiornata era ancora in scaricamento: se perdevi quella corsa, il pulsante restava morto per tutta la sessione, senza nessun errore da nessuna parte. Adesso l'elenco viene riletto nel momento in cui lo scaricamento arriva, e un evento che ancora non si trova viene scritto nel log di supporto insieme a quello che era stato chiesto. Nota anche che un evento appena scaricato non compare dentro a un AMS2 già avviato: c'è dopo che hai riavviato il gioco.

**Un pacchetto di skin installato che non vuole mostrare INSTALLED.** Il pallino non riguarda il file che hai copiato, riguarda le vernici presenti nel tuo gioco: conta quante delle livree del pacchetto riesce davvero a trovare. Riavvia prima AMS2, perché il gioco legge le livree solo all'avvio, e finché non lo fai non compaiono né il pallino né l'anteprima vera. Se continua a rifiutarsi, le vernici nel tuo gioco non portano i nomi che quel pacchetto usa, oppure dopo di lui è stato installato un secondo pacchetto per la stessa auto: con due pacchetti per un'auto, il pallino va solo a quello che corrisponde a più vernici. Avere 7-Zip installato conta solo per scompattare l'archivio, e il caso del 7-Zip mancante lo dice chiaramente: **Unpacking the file needs 7-Zip, and it was not found on this PC. Install it and drop the pack again.** Vedi [Skins](IT-Skins).

## Nomi ed etichette che sembrano sbagliati

**Mail con un nome interno di pista.** Le mail del dopo gara, **Times** (i tempi) e il registro delle gare stampavano località e variante incollate insieme — «Silverstone Silverstone_Intl_2019». Adesso si uniscono come si deve, quindi ti arriva il nome leggibile. Le voci già scritte in una carriera vecchia mantengono il testo vecchio.

**Una classe archiviata nella disciplina sbagliata.** La disciplina è quello che raggruppa le serie in famiglie e le colora in **Race** (il calendario delle gare) e in **Tree** (l'albero delle categorie). Viene ricavata dalla serie dove funziona e dichiarata esplicitamente dove la deduzione era sbagliata, e un gruppo di serie che prima finiva fra le monoposto — coppe turismo, scale d'ingresso, monomarca GT, prototipi — adesso è indicato per nome. Il Kartcross è rallycross, le Caterham sono la scala d'ingresso, e tutti e due corrispondono ovunque. Se una finisce ancora nella famiglia sbagliata, segnala il nome della serie. Vedi [Serie ed epoche](IT-Series-And-Eras).

**I ricordi che ti attribuiscono più padri.** Risolto. **Memories** (i ricordi) calcola il posto di ogni epoca nel tuo albero di famiglia a partire dall'anno di nascita sulla scheda del pilota, e due epoche cadute nella stessa generazione venivano chiamate entrambe tuo padre. Adesso solo il decennio più recente di una generazione è la linea diretta — padre, nonno, bisnonno — e il resto di quella generazione sono zii e prozii, così l'albero si legge come una famiglia sola. Un anno di nascita diverso sulla scheda sposta tutto l'albero, e questo è voluto, non un difetto. Vedi [Memories](IT-Memories).

## Volanti, pad e input

**Il volante ha smesso di funzionare nel gioco.** Comincia da qui, perché è quasi sempre la stessa cosa. Il mod entra in Automobilista 2 attraverso un file che mette accanto all'eseguibile del gioco prima di avviarlo, e quel file è `dinput8.dll`, cioè proprio la libreria di Windows che il gioco usa per leggere volanti e pedaliere. La nostra passa ogni chiamata dritta alla copia di Windows, quindi l'input passa intatto, ma una copia vecchia o danneggiata di quel file è un volante morto.

Tre fatti rendono ovvia la soluzione:

- L'app quel file lo toglie quando la chiudi, Alt+F4 compreso, e ripulisce un residuo al proprio avvio successivo se è stata terminata invece che chiusa. Windows non cancella un file che il gioco tiene aperto, quindi se AMS2 sta ancora girando l'app aspetta che esca; se il gioco resiste oltre quell'attesa, ci pensa il prossimo avvio dell'app.
- Premere **Play** ne scrive una copia nuova ogni volta. Un aggiornamento di AMS2 che lo cancella non mette a rischio niente: il **Play** successivo lo rimette.
- Avviare AMS2 direttamente da Steam, con l'app chiusa e quel file assente, ti dà il tuo gioco puro senza mod. È quella la prova per capire se il mod c'entra o no.

Quindi: chiudi AMS2, poi apri e chiudi l'app una volta, poi avvia AMS2 da Steam e controlla il volante. Se funziona, riavvia da **Play**. Se il file è ancora nella cartella del gioco con l'app chiusa, cancellalo a mano. E se avevi già un `dinput8.dll` tuo di un altro mod, il nostro non lo sovrascrive mai: il tuo viene spostato di lato con lo stesso nome più `.ztobak` in fondo e rimesso al suo posto quando il nostro se ne va — ma finché il nostro è lì, quell'altro mod è quello che non si carica. [Aggiornare e disinstallare](IT-Updating-And-Uninstalling) elenca tutto quello che il mod scrive nella cartella del gioco e chi riprende ciascuna cosa.

**Il volante non è elencato nell'app.** Quella è tutt'altra faccenda, e non è un guasto. **Settings** → **Controller / wheel** mostra quello che l'app riesce a vedere, e un dispositivo risulta assente finché non lo tocchi: *nessun dispositivo rilevato per ora. Premi un pulsante sul controller o sul volante con questa finestra davanti: il browser non rivela un dispositivo finché non lo fai.* Premi qualcosa con l'app in primo piano e compare, con il pulsante o l'asse che stai premendo mostrato dal vivo come **Button** o **Axis** e un numero. I comandi sono tenuti per dispositivo, quindi una postazione con volante, pad e button box ne ha tre serie separate e **Reset to defaults** annulla solo quella che stai guardando. La croce direzionale di un volante arriva come un asse e viene accettata come tale. Vedi [Navigare senza mouse](IT-Navigating-Without-A-Mouse).

**Un'ultima regola sull'input, per la preparazione stessa.** Mentre **Setting up your race…** è sullo schermo il gioco non distingue i tuoi clic da quelli del mod, e un tocco al volante finisce nello stesso menu. È questo che chiede **Don't touch the mouse, keyboard or wheel until you see ALL SET on screen.**

## Se qualcosa non torna

- **«Dice AMS2 didn't start in time, e avevo perfino spento l'antivirus»** - l'antivirus produce il pannello **AMS2 bridge could not start**, mai un timeout. Un timeout è Steam lento, una finestra di avvio che aspetta una risposta, o un avvio annullato. Lascia l'app aperta: si collega da sola quando il gioco finalmente risponde.
- **«Resta su Connecting… all'infinito»** - controlla che AMS2 sia davvero al suo menu principale e non dietro alla finestra di avvio di Steam, e che sia aperta una copia sola del gioco. Con due copie non si collega nessuna delle due.
- **«Il mio antivirus lo chiama virus. È sicuro, e cosa devo escludere?»** - prima confronta lo SHA-256 dell'installatore con l'elenco della release, poi segnala il rilevamento al tuo fornitore. Se vuoi comunque un'eccezione, sono tre cartelle: la cartella di installazione, `%LOCALAPPDATA%\ZeroToApex` e la tua cartella di Automobilista 2.
- **«Il gioco si è bloccato per minuti sul menu principale quando ho premuto Race»** - è la ricerca in memoria dietro a **Setting up your race…**. Non c'è più. Su una versione più vecchia, attiva **Low RAM (experimental)** e riavvia.
- **«Sono bloccato sulla schermata delle mani lontane»** - quell'avviso non blocca mai: conta alla rovescia e lancia lui la gara, e **Continue** lo salta. Quello che è bloccato sta dietro. Controlla che AMS2 stia girando e leggi il log di supporto.
- **«Il badge dice CHECK THE SETUP»** - leggi la seconda riga, che nomina i gruppi non andati a segno. Un preset rimasto attivo nel gioco, un cambio fatto a mano nei suoi menu o una finestra desktop nascosta in VR sono i tre motivi soliti.
- **«Non c'era né copertura né badge»** - qualcosa sta avvolgendo il renderer del gioco. Il log di supporto lo nomina, e per Smooth Motion di NVIDIA nomina anche l'interruttore.
- **«Ho vinto e non è stato registrato niente»** - Shared Memory. Il badge prima della partenza avrebbe detto **SHARED MEMORY OFF**. Impostala in AMS2 e riavvia il gioco.
- **«L'app sta ancora aspettando e io ho finito da un pezzo»** - tagliare il traguardo non è uscire dalla sessione. Esci al menu principale di AMS2 e l'app viene avanti con il tuo risultato.
- **«Sono rientrato ai box e mi ha scritto un DNF»** - ritirarsi in garage è un ritiro. Quando vuoi finire prima, usa **Simulate to end**.
- **«Il mio campionato segna P0»** - in quella serie non hai ancora registrato nessun appuntamento. Non è una stagione persa.
- **«Il REP nell'angolo è di quattro cifre e la mia reputazione no»** - quell'angolo è il tuo Rating. L'etichetta è sbagliata e verrà corretta.
- **«Continuo a vincere senza guidare»** - **Race simulation (debug)** è acceso. Spegnilo nella schermata **Play** o in **Settings**.
- **«L'IA si comporta in modo strano e non riconosco i nomi»** - riavvia prima AMS2 dall'app, dato che le griglie si leggono solo all'avvio. Se continua, la griglia è stata buttata via e il log di supporto dice perché.
- **«Un appuntamento di campionato non si apre»** - cerca sopra **By invitation**, **Requires superlicense**, **Requires DLC** o **One race per day**.
- **«L'app si chiude da sola senza errori»** - avvia una volta la versione attuale, lasciala chiudere e manda `app_panic.log` dalla cartella dei log insieme alla segnalazione.
- **«Il volante è morto nel gioco dopo un aggiornamento»** - chiudi AMS2, apri e chiudi l'app una volta perché ripulisca il file che mette nella cartella del gioco, poi prova il gioco direttamente da Steam.
- **«Il volante non è elencato in Settings»** - premi un pulsante con la finestra dell'app davanti. Prima non compare niente.
- **«Adesso voglio correre online»** - chiudi prima l'app e riavvia il gioco. I suggerimenti in caricamento dicono la stessa cosa.

## Vedi anche

- [Segnalare un problema](IT-Reporting-A-Bug)
- [Agganciarsi ad AMS2](IT-Linking-With-AMS2)
- [Requisiti e compatibilità](IT-Requirements-And-Compatibility)
- [Impostazioni obbligatorie di AMS2](IT-Required-AMS2-Settings)
- [Installazione](IT-Installing)
- [Aggiornare e disinstallare](IT-Updating-And-Uninstalling)
- [Leggere i tuoi risultati](IT-Reading-Your-Results)
- [Rivali e griglie](IT-Rivals-And-Grids)
- [Meteo e formato di gara](IT-Weather-And-Race-Format)
- [La gara di calibrazione](IT-The-Calibration-Race)
- [Soldi](IT-Money)
- [Gli eventi speciali](IT-Special-Events)
- [Skins](IT-Skins)
- [Memories](IT-Memories)
- [Navigare senza mouse](IT-Navigating-Without-A-Mouse)
- [Risoluzione dei problemi in VR](IT-VR-Troubleshooting)
- [Limiti noti](IT-Known-Limitations)
- [Glossario](IT-Glossary)

---

[English](Troubleshooting) · [Español](ES-Troubleshooting) · [Português](PT-Troubleshooting) · **Italiano** · [Deutsch](DE-Troubleshooting) · [Français](FR-Troubleshooting) · [Русский](RU-Troubleshooting) · [한국어](KO-Troubleshooting)

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
