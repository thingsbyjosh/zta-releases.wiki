# Domande frequenti

Risposte brevi alle cose che si chiedono più spesso, ognuna con il rimando alla pagina che la spiega per bene.

## Rating e REP sono due numeri

Sotto il tuo nome, nell'angolo in alto a destra di ogni schermata, l'app stampa **RATING** e un numero di quattro cifre. È il tuo livello sportivo, quello con cui ti misura una squadra.

I punti reputazione sono un altro numero. Partono da 0, restano a due o tre cifre per parecchio tempo e compaiono in **Risultati** come scheda **REP**, accanto alla scheda **ELO**, ciascuna con il suo prima, dopo e variazione.

Sapere qual è quale decide come leggi un requisito. Un requisito di quattro cifre sta chiedendo Rating. Un sedile bloccato con **Richiede reputazione Title (REP 400)** sta chiedendo punti reputazione.

Nessuno dei due numeri apre categorie. Quello lo fa il tuo livello di carriera, l'XP lo alza, e ogni livello richiede anche una licenza di guida. [Glossario](IT-Glossary) li separa e dice cosa muove ciascuno.

## Cosa serve per la versione 0.8.3?

Automobilista 2 **1.7.0** (build 1.7.0.24 e 1.7.0.25). Sulle build più vecchie l'app risponde **Versione di AMS2 non supportata**. Se resti sul ramo `previousbuild` di Steam, tieni Zero to Apex 0.8.2. Fai una copia di `%LocalAppData%\ZeroToApex\saves` prima di installare, non riaprire con la 0.8.2 una carriera aggiornata, e dopo vai in **Impostazioni** → **Asset di gioco** → **Rigenera**. [Versioni e aggiornamenti](IT-Versions-And-Updates)

## Licenze di guida

Dalla 0.8.3 le licenze si guadagnano correndo, dalla licenza Nazionale fino alle superlicenze, e servono anche ai piloti IA. **Profilo** → **Licenze di guida** mostra quello che hai, cosa viene dopo e cosa sta per scadere. Una squadra che non può ingaggiarti dice quale licenza manca. Le carriere che hai già ricevono le licenze che i loro risultati hanno guadagnato. I campionati di formula ambientati prima del 2015 non ne richiedono nessuna: compra la vettura e paga la gara. [Glossario](IT-Glossary) ha i requisiti.

## Livelli Patreon

I sostenitori dei livelli più alti sono riconosciuti dalla 0.8.3. Esci da Patreon nell'app (**Disconnetti**) e ricollegati per aggiornare il tuo livello.

## Prima di installare

Ti servono Windows 10 o 11 a 64 bit e Automobilista 2 comprato su Steam e avviato almeno una volta, così che il gioco abbia creato la sua cartella utente. Linux, Proton e lo Steam Deck non sono supportati e non vengono provati. [Requisiti e compatibilità](IT-Requirements-And-Compatibility) spiega perché quella risposta è più netta di «tanto è solo un'app per Windows».

Non ti servono tutti i DLC. In **Albero** le categorie che richiedono contenuto a pagamento portano l'etichetta viola **DLC**; il resto gira su contenuto che il gioco ti ha già dato. Un circuito mancante non annulla un appuntamento, lo sposta, e la scheda in **Gara** lo dice con **⇄ swapped**; una categoria senza nessuna auto utilizzabile invece si blocca, con **Richiede DLC** e il nome del pacchetto. [DLC e contenuti mancanti](IT-DLC-And-Missing-Content)

I tre schermi sono supportati. Quello che ferma una postazione a tre schermi è quasi sempre la modalità video dietro, perché quelle configurazioni sono di solito lasciate a schermo intero e il passaggio **Requisito schermo** della procedura guidata al primo avvio non diventa verde finché non legge la modalità senza bordi. **Correggilo per me** la imposta a gioco chiuso.

Ogni tanto gli antivirus reagiscono all'app, perché darti un modo carriera vuol dire agganciare uno strato al gioco mentre gira. Il download è firmato e ogni release pubblica un elenco di impronte SHA-256, così puoi verificare il file che hai prima di eseguirlo. Se decidi di fare un'eccezione, tre cartelle coprono tutto quello che l'app tocca: la cartella in cui hai installato, `%LOCALAPPDATA%\ZeroToApex` e la cartella di Automobilista 2. [Installazione](IT-Installing) ha l'ordine completo da seguire, quarantena per prima. L'antivirus ha una sua schermata, **Il bridge di AMS2 non si è avviato**, quindi non è mai la causa di un timeout in avvio.

Tutto quello che fa la carriera è per un giocatore solo. La tua gara viene scritta dentro al Custom Race di Automobilista 2 e il risultato riletto da lì, quindi niente di tutto questo tocca le lobby online, e non è previsto nessun co-op né nessuna carriera condivisa. [Limiti noti](IT-Known-Limitations)

## Deve essere l'app ad avviare il gioco

Premi **Gioca**. L'app mette il suo file ponte nella tua cartella di Automobilista 2, avvia il gioco tramite Steam e resta in conversazione con lui. Avviare AMS2 per conto tuo, da Steam o da un collegamento, ti dà AMS2 puro senza mod: Windows legge quel file solo quando il gioco parte, quindi a un gioco già avviato non ci si può unire dopo. Non c'è nessuna impostazione che lo cambi, e il pulsante propone invece **Riavvia AMS2**. [Agganciarsi ad AMS2](IT-Linking-With-AMS2)

Due impostazioni dentro al gioco devono essere giuste. **Shared Memory** deve stare su **Project CARS 2** nelle opzioni di sistema del gioco, con un riavvio dopo: senza, il mod non vede mai la tua gara partire né finire, quindi non viene conteggiato niente. E AMS2 deve girare in modalità finestra senza bordi, perché l'app copre la finestra del gioco mentre gestisci la carriera e restituisce lo schermo quando guidi. La procedura guidata al primo avvio controlla tutte e due. [Impostazioni obbligatorie di AMS2](IT-Required-AMS2-Settings)

**AMS2 non si è avviato in tempo.** non è la fine del tentativo. L'app aspetta circa due minuti, e le cause abituali stanno dalla parte di Steam: un aggiornamento, una compilazione degli shader dopo una patch, un disco freddo, o la finestra di avvio di Steam rimasta aperta ad aspettare una risposta che nessuno le ha dato. Lascia l'app aperta: si collega da sola quando il gioco finalmente risponde.

**Connessione…** per un po' non vuol dire niente di per sé, perché AMS2 ci mette molto più di qualche secondo a raggiungere il suo menu principale, e in VR ancora di più. Consideralo un problema vero solo quando il gioco è fermo da un po' sul suo menu principale. L'unica causa che vale la pena conoscere è che il collegamento può tenerlo una copia sola del gioco: con due AMS2 aperti, non si collega nessuno dei due. [Risoluzione dei problemi](IT-Troubleshooting)

## La preparazione della gara

Mentre il mod scrive la tua gara, lascia stare mouse, tastiera e volante finché la copertura non si alza. Un tuo clic finisce nello stesso menu e la disfa. Poi leggi il badge invece di guardarlo di sfuggita.

| Badge | Cosa fare |
|---|---|
| **TUTTO PRONTO** | Parti. Diversi valori non compaiono sulla schermata Custom Race finché la gara non carica, quindi non «correggere» niente. |
| **CONTROLLA IL SETUP** | Una parte non è andata a segno, e la riga sotto nomina i gruppi. **AUTO** o **CIRCUITO** lì vuol dire che la gara non è quella che dice il tuo calendario. Torna indietro e riavvia. |
| **SHARED MEMORY DISATTIVATA** | Questa gara non verrà conteggiata per niente. Sistema l'impostazione in AMS2 e riavvia il gioco prima di guidare. |

Tre cose fanno arrivare una preparazione a metà: un preset rimasto attivo nel gioco, che filtra l'elenco delle piste e scrive le proprie regole nella stessa schermata in cui scrive il mod; un'auto o un circuito che hai cambiato a mano nei menu del gioco fra un avvio e l'altro; e, in VR, una finestra desktop ridotta a icona o nascosta mentre il mod la sta pilotando. In un weekend multiclasse è normale che **RIVALI** risulti diverso: è il gioco a decidere come dividere le auto fra le classi.

Il numero che conta per capire quanto starai in pista è quello grande sotto **DURATA GARA**, non l'intestazione dell'appuntamento: un appuntamento di sei ore al 25% è comunque un'ora e mezza. Accorciare una gara di calendario non ti costa niente, perché il premio è quello dell'appuntamento qualunque distanza tu percorra. Gli eventi speciali sono l'eccezione e lo dicono sotto ai pulsanti. Se il selettore è disattivato, cerca il lucchetto dorato nell'intestazione: **MISURAZIONE: TUTTO FISSO**, **TRYOUT: TEAM CAR** e una sostituzione accettata fissano la durata, mentre **FISSATO DA CONTRATTO** e **LIVREA DEL CAMPIONATO** no. [Meteo e formato di gara](IT-Weather-And-Race-Format) · [La schermata di pre-gara](IT-Pre-Race)

## Risultati che non arrivano e risultati che si leggono male

Tagliare il traguardo e uscire dalla gara sono due passaggi diversi, e l'app aspetta il secondo. Leggi il titolo sulla schermata d'attesa: **Gara avviata** vuol dire che la gara non è ancora registrata, **Gara chiusa** vuol dire che il tuo risultato esiste e sta aspettando che tu esca dalla sessione e torni al menu principale del gioco.

Una gara che non è stata conteggiata proprio è quasi sempre **Shared Memory**. Prima della partenza il badge nel gioco avrebbe detto **SHARED MEMORY DISATTIVATA**. L'altra causa è una gara che non è quella preparata dall'app: cambia la pista o la classe nei menu del gioco dopo che il mod ha scritto la tua gara e il risultato viene buttato via. Vale anche per la gara di taratura, ed è il motivo per cui può continuare a esserti richiesta dopo che l'hai già corsa.

Rientrare in garage è un ritiro, quindi prendi **DNF** invece del posto in cui stavi girando. Se hai finito prima, usa il **Simulate to end** del gioco prima di lasciare la sessione. Le penalità non vengono lette per niente: il mod guarda i contatti, i giri invalidati, le bandiere nere e i danni, quindi una penalità per eccesso di velocità ai box ti arriva solo attraverso la posizione con cui chiudi, e una penalità in tempo che il gioco aggiunge dopo la bandiera arriva troppo tardi per essere vista. [Leggere i tuoi risultati](IT-Reading-Your-Results) · [Limiti noti](IT-Known-Limitations)

**P0** e zero punti in un campionato a cui ti sei iscritto non è una stagione cancellata. **I MIEI CAMPIONATI** stampa il tuo posto nella tabella della serie, e in quella tabella non ci sei finché non viene registrato un appuntamento. In **Tempi**, un trattino in **GAP** vuol dire «qui non c'è un distacco affidabile» e mai «doppiato», e il registro tiene le tue ultime 80 gare. [Championships](IT-Championships) · [Tempi di gara](IT-Times)

## Soldi

Parti con 20.000 crediti. Restare senza soldi non chiude una carriera: il saldo non può scendere sotto zero, il pulsante di avvio diventa **Need · Cr N** e semplicemente non fa niente, e il premio assicurativo di stagione viene saltato invece che addebitato, per essere poi preso quando puoi coprirlo.

Puoi vendere le vetture che possiedi, da **Garage**. Una vettura si vende per una quota del suo prezzo che cala con la distanza che ci hai corso, e paga in base a quanto l'hai pagata. Non puoi vendere un'auto iscritta a una gara non ancora chiusa, l'unica auto che copre un contratto attivo, o un regalo. Le vetture comprate prima della 0.8.3 si rivendono ancora alla vecchia maniera.

Il negozio degli sponsor non è una scheda. È un passaggio dopo **Risultati**, e si apre solo se chiudi nei primi tre della tua classe. Uno che hai lasciato lì ti aspetta: **Sponsor** porta **Shop pending from your last race — Open** finché non lo usi. [Il negozio degli sponsor](IT-Card-Shop) · [Carte sponsor](IT-Sponsor-Cards)

Due addebiti vengono confusi. La **Franchigia** su **Risultati** è la tua franchigia sulle riparazioni di quel weekend, e cresce con quanto è stata colpita forte l'auto. L'**Premio assicurativo** a **Fine stagione** è quello annuale, addebitato per i tuoi contratti quando cambia l'anno.

Una serie che sembra non pagare niente di solito ha un problema di auto e non di montepremi. Le categorie d'epoca e i prototipi di vertice girano su montepremi sottili di proposito: correrci a noleggio può costare più di quanto renda vincere, e la stessa serie diventa redditizia con un'auto tua. Lo stesso conto va fatto prima di un evento speciale. [Soldi](IT-Money) · [Gli eventi speciali](IT-Special-Events)

## Contratti, offerte e calendario

Non c'è nessuna scheda Market e nessun tavolo di trattativa. Tutto quello che riguarda i sedili vive in **Paddock**, in quattro schede: **Offerte**, **Cercasi pilota**, **I miei contratti** e **Il paddock**.

Candidarti ti mette in una rosa e la squadra decide dopo due tue gare o tre settimane, a seconda di quale arriva prima. Se chiede una prova su strada, vincerla ti dà il sedile. Un rifiuto nomina il motivo, licenza mancante compresa.

Ogni campionato apre la sua finestra di mercato quando mancano tre round e la chiude due settimane dopo il suo round finale. La tua prima stagione parte con le offerte dopo la gara di calibrazione.

L'orologio si muove solo quando lo muovi tu, e non torna mai indietro. Iscriverti a un round che è a settimane di distanza porta avanti il tempo giorno per giorno, dopo una conferma che ti dice i round che perderai e le offerte che scadono per strada. **Avanza il tempo** ha anche **+1 giorno** e **+1 settimana**.

Saltare un round di una serie sotto contratto conta come assenza, fino a tre: l'avviso mostra quante ne hai, e al limite la squadra chiude il contratto, addebita la clausola di rescissione e ti toglie reputazione. Entrare a stagione iniziata chiude i round precedenti senza contarli. Due round lo stesso giorno si accavallano. Sotto contratto l'auto e la livrea sono della squadra, segnate **FISSATO DA CONTRATTO** nella schermata pre-gara. [Contratti](IT-Contracts) · [Il mercato piloti](IT-The-Driver-Market) · [L'orologio e il calendario](IT-The-Clock-And-The-Calendar)

## L'IA e lo schieramento attorno a te

**Ritmo di carriera**, la scelta fra Easy / Normal / Hard che fai quando crei la carriera, scala di un quarto in più o in meno il denaro, la REP e gli XP che guadagni. L'IA non la tocca. La puoi cambiare più tardi in **Impostazioni**, e vale dal tuo prossimo risultato.

Il livello dell'IA è un blocco a parte in **Impostazioni**, sulla scala da 70 a 120 di AMS2. **Media** non scende mai sotto 80 perché 80 è il fondo della sua fascia; **Facile** è il preset che gira sotto, e **Adattiva** e **Fissa** arrivano entrambi a 70. Con un preset il numero viene dal livello della serie in cui entri, quindi una serie di basso livello resta gentile per quanto in alto vada la fascia: **Fissa** è la modalità che gira esattamente il numero che scrivi, ovunque. Niente del cambio d'anno alza nessuno di questi valori.

Su **Adattiva**, il numero grande sulla scheda è il tuo livello — la media fra le tue categorie più la tua **Aggiustamento manuale** — mentre una gara gira sul numero di quella categoria, ed è il motivo per cui l'app e il gioco possono non essere d'accordo. Passa il puntatore sul numero e leggi **PER CATEGORIA**.

L'aggressività su **Bassa** non disinnesca lo schieramento. Abbassa quanto tutti attaccano e difendono; il rivale scritto aggressivo resta l'auto più aggressiva in pista, e sopra **Media** il gioco appiattisce tutti i piloti sullo stesso valore. Una gara ignora del tutto l'impostazione: un **TEST DI SUPERLICENZA** gira sempre al massimo. [Difficoltà e IA adattiva](IT-Difficulty-And-Adaptive-AI)

Quando le griglie dei piloti cambiano, l'app le ricarica nel gioco in esecuzione, anche se lasci una gara in anticipo. Ti chiede di riavviare solo se non ci riesce, con **Le griglie in pista non sono aggiornate** e un pulsante **Riavvia AMS2 ora**. Se non riconosci proprio i nomi, la griglia è stata buttata via invece che lasciata vecchia, e il motivo abituale è un pacchetto di livree che ha rinominato le vernici a cui la griglia punta. I tuoi file Custom AI non vengono mai distrutti: la prima volta che tocca una classe il mod mette da parte il tuo file e lo conserva, e **Ripristina originali** te li restituisce tutti. Quel ripristino regge fino al prossimo avvio, perché **Gioca** riscrive le griglie. [Rivali e griglie](IT-Rivals-And-Grids)

## Contenuti, skin ed eventi

Un'auto che sparisce da **Garage** la prima volta che ti colleghi non è stata cancellata. Prima che AMS2 sia girato almeno una volta insieme all'app non viene filtrato niente; la prima lettura della tua installazione toglie quello che non puoi usare. **Impostazioni** → **Contenuti e DLC** → **Gestisci** nomina il pacchetto e dice quale dei tre motivi vale: **Non rilevato**, **Non è nel tuo account Steam**, oppure una riga che hai messo tu su **No**. [Garage](IT-Garage) · [DLC e contenuti mancanti](IT-DLC-And-Missing-Content)

Un pacchetto di skin che non vuole mostrare **INSTALLATO** viene giudicato sulle vernici che riesce a trovare nel tuo gioco, non sul file che hai copiato. Riavvia prima AMS2, perché il gioco legge le livree solo all'avvio. Avere 7-Zip installato conta solo per scompattare l'archivio, e quando manca l'app lo dice chiaramente. [Skins](IT-Skins) · [Livree e pacchetti di skin](IT-Skins-And-Liveries)

Gli eventi speciali seguono l'orologio del mondo reale e non la tua data di carriera, quindi far avanzare l'orologio non ne apre né ne chiude nessuno. È cliccabile solo una scheda **LIVE**; **RICHIEDE {PRODUCT}** vuol dire che l'evento gira su contenuti che non possiedi e si apre da solo quando li possiedi; un velo tratteggiato **CONTENUTO SUPPORTER** ti manda su Patreon invece che in gara. I crediti sono l'unico premio annunciato in anticipo: il montepremi in REP salta fuori su **Risultati**, e l'XP è piccolo di proposito, perché un evento viene conteggiato come una gara di livello base. [Gli eventi speciali](IT-Special-Events)

## Nel visore

Due interruttori vengono confusi. **Modalità di avvio** è quello che avvia il gioco in VR — **Schermo** o **VR**, con la scelta del runtime accanto fra **SteamVR**, **Oculus VR** e **Scegli in Steam**. **Pannello overlay VR** è un'altra cosa: il pannello sospeso che mostra l'app dentro al visore. Spegnere il pannello non ti impedisce di giocare in VR, e accenderlo non è quello che fa funzionare la VR.

Il pannello parte quando premi **Gioca**, non quando apri l'app, quindi l'ordine che funziona è premere **Gioca** e poi mettersi il visore mentre il gioco carica. Si apre nei menu e si ritira mentre guidi, e in pista non c'è niente che lo riporti indietro. **Scegli in Steam** è la strada che serve alla compensazione delle pedane dinamiche, e non prepara niente nel visore, perché l'app non può sapere quale opzione hai cliccato nella finestra di Steam. [Giocare in VR](IT-Playing-In-VR) · [Navigare senza mouse](IT-Navigating-Without-A-Mouse) · [Risoluzione dei problemi in VR](IT-VR-Troubleshooting)

## Il salvataggio, gli aggiornamenti e come farsi aiutare

La tua carriera sta in `%LOCALAPPDATA%\ZeroToApex`, non dentro al salvataggio di AMS2, e gli aggiornamenti non la toccano mai. Puoi tenere tre carriere insieme, una per slot, ognuna con i suoi soldi, i suoi contratti e la sua difficoltà per categoria. Per farne una copia di sicurezza, chiudi il gioco e copia la sua cartella fuori dalla cartella dei salvataggi. [Dove vive il tuo salvataggio](IT-Where-Your-Save-Lives)

L'app controlla se c'è una nuova versione ogni volta che si apre. **Più tardi** nasconde quel pannello fino alla prossima apertura dell'app, non è un rifiuto definitivo, e **Installa ora** scarica, installa e riavvia l'app al posto tuo. Dopo riavvia anche AMS2, così il gioco rilegge le griglie. [Versioni e aggiornamenti](IT-Versions-And-Updates)

Disinstallare lascia in pace le tue carriere, a meno che tu non spunti **Delete the application data** nella pagina di conferma del disinstallatore. Rimette al loro posto i tuoi file IA originali e toglie il file attraverso cui si carica; quello che di proposito non tocca è la cartella delle livree del gioco, perché quelle vernici sono contenuto di gioco e lì ci stanno anche i pacchetti di altre persone. [Aggiornare e disinstallare](IT-Updating-And-Uninstalling)

L'app è disponibile in tredici lingue: inglese, spagnolo, tedesco, francese, italiano, portoghese (Portogallo e Brasile), russo, coreano, cinese semplificato, turco, polacco e ungherese. Scegli la tua dalla bandiera nella barra in alto. [Aiutare con la tua lingua](IT-Helping-With-Your-Language) spiega come correggere una traduzione o aggiungerne un'altra.

Quando segnali qualcosa, i file da allegare sono quelli dietro a **Impostazioni** → **Supporto** → **Vedi registro**, e la versione da indicare è in **Impostazioni** → **Aggiornamenti** alla riga **Current version:**. In quella cartella sono scritti ogni tentativo di avvio, ogni addebito, ogni cambio di difficoltà e ogni collegamento caduto. [Segnalare un problema](IT-Reporting-A-Bug)

## Se qualcosa non torna

- **«Vinco ogni gara senza guidare e i risultati sembrano finti»** - **Simulazione di gara (debug)** è acceso. Cerca il pallino ambra **SIM** nella barra in alto; l'interruttore è in **Impostazioni** → **Preferenze app**, con una copia nella schermata **Gioca**.
- **«Le schede sono sparite»** - si nascondono mentre una gara è avviata. **Indietro** ti riporta a **Hub** (la schermata iniziale), e tornano quando il risultato è arrivato.
- **«Sono bloccato sulla schermata delle mani lontane»** - non blocca mai: conta alla rovescia e lancia lei la gara, e **Continua** la salta. Quello che è bloccato sta dietro, nel gioco.
- **«Ho preso un DNF per una gara a cui non ho mai partecipato»** - eri iscritto. Un contratto ti iscrive alla stagione per cui firmi.
- **«Due gare a giorni di distanza e l'app le chiama accavallamento»** - un appuntamento occupa il suo weekend, non solo la sua data, e più grossa è la categoria più weekend si prende.
- **«Non riesco più a scegliere la livrea»** - un contratto fissa auto e vernice. L'intestazione pre-gara dice **FISSATO DA CONTRATTO**.
- **«La classifica mi conta due volte»** - le tabelle sono archiviate sotto il nome che riporta il gioco, non quello sulla tua scheda pilota. Dopo un cambio di nome il mod unisce le tue righe; vedi [Limiti noti](IT-Known-Limitations).
- **«Ho la superlicenza e i round sono ancora bloccati»** - quel campionato è anche una griglia chiusa. La licenza lo apre; il sedile arriva comunque da un contratto. [Superlicenze](IT-Superlicenses)
- **«Un appuntamento del calendario rifiuta il clic»** - cerca sulla scheda **Su invito**, **Richiede superlicenza**, **Richiede DLC** o **Una gara al giorno**.
- **«P4 è archiviata sotto P3»** - è corretto. Le classi prototipi contano all'indietro, quindi P4 è quella d'ingresso. Il livello leggilo dalla colonna in **Albero**.
- **«Tutte le auto nell'app sembrano uguali»** - le foto delle auto vengono costruite dalla tua copia del gioco e quel passaggio l'hai saltato. **Impostazioni** → **Asset di gioco** → **Rigenera**.
- **«C'è la safety car in ogni gara»** - **Safety car / Full Course Yellow** parte da **ON** e impone la regola su tutto il calendario. **No** la toglie.
- **«Le gomme non si consumano mai»** - **Usura gomme** su **Ereditato** vuol dire che sta girando la tua impostazione di Automobilista 2. Con **ON**, il mod scala l'usura per le gare più corte.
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

_Zero to Apex 0.8.3 - page reviewed 2026-12-22._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
