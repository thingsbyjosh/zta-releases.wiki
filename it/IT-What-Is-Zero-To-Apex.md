# Che cos'è Zero to Apex

Zero to Apex è un modo carriera per Automobilista 2: un'app a parte che gira di fianco al gioco, ti fa partire senza contratto e con zero reputazione, e ti fa guadagnare ogni singolo passo. La prima schermata della procedura guidata lo definisce *A living career layer for Automobilista 2*, uno strato di carriera vivo per Automobilista 2.

## Che cosa aggiunge, e che cosa lascia stare

AMS2 ha già le auto, i circuiti e le corse. Quello che non ha è un motivo per iscriversi a una gara piuttosto che a un'altra. È la parte che aggiunge Zero to Apex:

- Un calendario che va solo avanti. **Race** (la scheda del calendario) distende la stagione giorno per giorno sotto **Continuous clock · manage your schedule**, e una data che ti sei lasciato alle spalle resta alle spalle.
- I contratti. Le squadre ti offrono un sedile, tu tratti, e o centri l'obiettivo o perdi il posto.
- I soldi. Ogni gara ha una quota d'iscrizione e un premio, e puoi chiudere la stagione più povero di come l'hai aperta.
- Una scala di sette livelli, da **Karting & Club** fino a **Works**, e le condizioni che decidono quali serie ti lasciano entrare.
- Un paddock che si muove da solo. I piloti IA hanno contratti, cambiano squadra, si ritirano e vengono promossi che tu stia guardando o no.

La guida resta intatta. Ogni gara è una normale gara di AMS2, nel tuo gioco, con il tuo volante, i tuoi aiuti e il tuo assetto. L'app scrive la gara dentro il Custom Race del gioco al posto tuo, si toglie di mezzo e rilegge il risultato quando hai finito.

## Un weekend di gara, dall'inizio alla fine

Prima di tutto questo c'è una gara sola. In una carriera nuova **Race** non ha nessun calendario dentro: la scheda contiene una sola **Calibration race**, la gara di misura, con auto e circuito già scelti e un unico pulsante, **Start calibration**. Corrila e il calendario compare.

1. Apri **Race**. I round sono raggruppati per giornata. Ogni card porta la classe, il circuito, la lunghezza, la dimensione della griglia e una targhetta dorata **PRIZE** con il premio; una card chiusa dice che cosa le serve, con formule come **Requires superlicense** (serve la superlicenza) o **Requires DLC** (serve un DLC). Premi **ENTER →**.
2. La schermata pre-gara mette un prezzo sul weekend. **RACE LENGTH** ti lascia accorciare la distanza, il pannello dei costi mostra l'**estimated total race cost**, il costo totale stimato, e tu scegli l'auto: una da **YOUR GARAGE**, il tuo garage, oppure una fra quelle **AVAILABLE FOR THIS EVENT**, disponibili per l'evento, che puoi comprare con **BUY** o noleggiare con **RENT**. **RACE THIS CAR** fa partire tutto.
3. L'app scrive la gara nel Custom Race di AMS2, si fa da parte da sola e ti dice **Switch to Automobilista 2 to drive. Your result appears here once the race settles.**: passa ad AMS2 e guida, il risultato comparirà qui appena la gara viene registrata.
4. Guidi in AMS2, fino in fondo.
5. Quando il mod ha registrato la gara l'app dice **Race scored**: *Your result is in. Exit the race in Automobilista 2 to get back to the main menu, and it opens here.* Il risultato c'è; esci dalla sessione in AMS2 e torna al menu principale del gioco, e si apre qui. Tagliare il traguardo non basta: la schermata dei risultati aspetta che tu sia tornato al menu principale di AMS2.
6. Si aprono i **Results**: la tua posizione d'arrivo, i soldi spiegati riga per riga e le schede **ELO**, **REP** ed **EXP** che dicono che cosa ha fatto quella gara alla tua carriera.

Una giornata può contenere più di un round, e quando succede il calendario ci stampa sopra **One race per day**, una gara al giorno: se entri in una, l'altra diventa un ritiro. Tutto il resto — riparazioni, pagamenti degli sponsor, classifiche, l'umore della squadra nei tuoi confronti — si sistema a partire da quel risultato senza che tu faccia niente.

## Due programmi, una carriera

L'app non sostituisce AMS2 e senza AMS2 non funziona. Premi **Play** e lancia il gioco tramite Steam e ci si aggancia. Non può agganciarsi a un gioco già aperto: in quel caso il pulsante diventa **Restart AMS2**, riavvia AMS2, e premendolo ti spiega il perché — *Windows only reads the overlay file when the game starts, so it has to be restarted. Any race in progress will be lost.*, cioè Windows legge il file del mod solo all'avvio del gioco, quindi il gioco va riavviato e qualsiasi gara in corso andrà persa — e si trasforma in **Yes, close and restart**. Quindi AMS2 si avvia dall'app, non da Steam.

Dentro AMS2 due cose devono essere a posto, e l'app le controlla entrambe. Il gioco deve girare in finestra senza bordi, perché l'app copre la finestra del gioco mentre gestisci la carriera. E **Shared Memory** deve stare su **Project CARS 2** nelle opzioni del gioco: senza, per dirla con l'avviso, *the mod can't read results or settle your races*, il mod non può leggere i risultati né registrare le tue gare.

La prima volta che la apri, una procedura in cinque passi sceglie la lingua, trova l'installazione e la cartella utente del gioco, controlla la modalità di visualizzazione, si offre di costruire le foto delle auto e le mappe dei circuiti dalla tua copia del gioco, e si chiude su **Your career**. Le immagini sono il passo lento, ed è l'unico che puoi saltare: l'app lavora con dei segnaposto finché non le generi, e **Settings** → **Game assets** le fa più tardi con **Regenerate**.

Per mettere in pista i tuoi rivali, il mod scrive griglie IA tutte sue nella cartella utente di AMS2, facendo prima una copia di sicurezza di eventuali file già presenti. **Settings** → **Game files** ha un pulsante **Restore originals** che rimette i tuoi e toglie quelli del mod — chiudi prima AMS2, perché il gioco tiene quei file aperti mentre gira. AMS2 legge le griglie solo all'avvio, quindi quando i piloti cambiano sedile l'app mostra un avviso in cima con un pulsante **Restart AMS2 now**.

La tua carriera non è dentro il salvataggio di AMS2. Vive in una cartella sua, `%LOCALAPPDATA%\ZeroToApex`, ed è il motivo per cui aggiornare il gioco non mette a rischio i tuoi progressi. Puoi tenere più carriere in parallelo: **Settings** → **Profiles** ne tiene una per profilo, in modalità **Career** o in **Sandbox**, che l'app descrive così: *everything unlocked from the start plus 10,000,000 CR. No calibration race.* — tutto sbloccato fin dall'inizio più 10.000.000 di crediti, e niente gara di calibrazione.

## L'app, scheda per scheda

In cima alla finestra corrono tredici schede, in quest'ordine.

| Scheda | A che cosa serve |
|---|---|
| [Hub](IT-Hub) | La carriera a colpo d'occhio: contratti, crediti, rating, che cosa sta arrivando. |
| [Race](IT-Race) | Il calendario generale. È da qui che partono le gare. |
| [Tree](IT-Tree) | Tutta la scala in un'unica griglia, disciplina per disciplina, con quello che pretende ogni serie ancora chiusa. |
| [Championships](IT-Championships) | I campionati a cui sei iscritto, quelli a cui potresti iscriverti e le classifiche. |
| [Tempi di gara](IT-Times) | Tutte le gare che hai corso, con griglia completa e tempi sul giro. |
| [Paddock](IT-Paddock) | Le offerte, chi guida dove e fino a quando, e a chi sei legato. Tre sotto-schede: **OPPORTUNITIES**, **THE PADDOCK**, **MY CONTRACTS**. |
| [Sponsors](IT-Sponsors) | Le tue carte sponsor: quelle che pagano e quelle in panchina. |
| [Memories](IT-Memories) | Le epoche storiche. Ci entri quando possiedi un'auto di quel periodo. |
| [Profile](IT-Profile) | Il tuo palmarès completo: fascia di rating, posizione mondiale, arco di carriera, superlicenze. |
| [Inbox](IT-Inbox) | La posta di Atenea, il tuo manager, più offerte, rinnovi e interviste. |
| [Garage](IT-Garage) | Le auto che possiedi. Un sedile di squadra ti presta un'auto; possederne una ti permette di iscriverti per conto tuo. |
| [Skins](IT-Skins) | Le livree per le tue auto e i pacchetti che puoi installare nel gioco. |
| [Settings](IT-Settings) | Difficoltà, preferenze dell'app, profili, file e immagini del gioco, il tuo account e il registro di supporto. |

Non esiste una scheda Market. Il mercato piloti vive dentro **Paddock**, nella sua prima sotto-scheda, **OPPORTUNITIES**: è lì che arrivano le offerte ed è lì che ti manda il resto dell'app quando ti dice di andarle a guardare. Ne parla [La schermata Market](IT-Market).

Alcune schermate non sono schede e si affacciano solo quando arriva il momento: [La schermata di pre-gara](IT-Pre-Race) prima di scendere in pista, [La schermata Negotiation](IT-Negotiation) quando rispondi a un'offerta, [I provini](IT-Tryouts) quando una squadra vuole prima vederti guidare, [Il negozio degli sponsor](IT-Card-Shop) dopo un podio e [Il cambio di stagione](IT-Season-Rollover) a fine dicembre.

## Rating e reputazione, e un'etichetta che mente

La carriera gira su due numeri distinti, ed è qui che si incaglia la maggior parte dei nuovi.

Il tuo **Rating** è il tuo livello sportivo. Parte da 1250, ha sempre quattro cifre e si muove in base a chi ti lasci dietro. La tua **Reputation** è quanto sei conosciuto, contata in punti. Parte da 0, resta piccola a lungo e si muove in base a dove arrivi e a che cosa dici alla stampa.

L'angolo in alto a destra dell'app, sotto il tuo nome, mostra l'etichetta **REP** seguita da un numero di quattro cifre. **Quel numero è il tuo Rating, non i tuoi punti reputazione.** L'etichetta è nel posto sbagliato e verrà corretta. Fino ad allora, leggi quell'angolo come il tuo Rating; i punti reputazione sono la cifra piccola in **Paddock** → **OPPORTUNITIES**, sotto l'intestazione **REPUTATION**. [Glossario](IT-Glossary) affianca le due scale, insieme a **XP**, che è un terzo numero ancora ed è l'unico che alza il tuo livello di carriera.

## Che cosa non fa

Non guida al posto tuo e non decide la tua gara. Ogni risultato che registra è un risultato che hai prodotto tu in AMS2.

Non ti regala contenuti che non possiedi. Un round le cui auto richiedono un pacchetto che non hai comprato resta chiuso e dice **Requires DLC**, con il nome del pacchetto accanto. Un round il cui *circuito* appartiene a un pacchetto che non hai non viene chiuso: si sposta su un circuito che possiedi e porta la targhetta **swapped**, sostituito, e passandoci sopra il puntatore ti dice su quale circuito si sarebbe corso e a quale pacchetto appartiene. **Settings** → **Content & DLC** elenca quello che ha trovato nella tua installazione.

Non tocca le auto, i circuiti o la fisica del gioco. Quello che aggiunge alle cartelle di AMS2 sono le sue griglie IA, più l'impostazione di visualizzazione se gli hai chiesto tu di sistemarla — e di entrambe tiene una copia di sicurezza. **Restore originals** restituisce le griglie.

## Se qualcosa sembra sbagliato

- **"L'angolo dice REP ma quel numero sembra il mio ELO"** - è il tuo Rating. L'etichetta è sbagliata e verrà corretta. I punti reputazione stanno in **Paddock** → **OPPORTUNITIES**, sotto **REPUTATION**.
- **"Ho tagliato il traguardo e l'app aspetta ancora"** - se dice **Race scored**, esci dalla sessione in AMS2 e torna al menu principale del gioco: la schermata dei risultati si apre lì. Se non registra proprio niente, controlla **Shared Memory** nelle opzioni di AMS2. Deve dire **Project CARS 2**, e dopo averlo cambiato il gioco va riavviato.
- **"Ho avviato AMS2 da Steam e l'app non si aggancia"** - non può agganciarsi a un gioco che era già in esecuzione. Il pulsante diventa **Restart AMS2**; premilo due volte e chiude AMS2 e lo riavvia per te. La prossima volta parti da **Play** nell'app.
- **"I piloti in pista non sono quelli che l'app aveva elencato"** - AMS2 legge le griglie solo all'avvio. Riavvia il gioco; quando è questo il motivo, l'app mostra un avviso con il pulsante **Restart AMS2 now**.
- **"L'app dice che la mia versione di AMS2 non è supportata"** - un aggiornamento del gioco è arrivato prima di un aggiornamento del mod. Cerca un aggiornamento del mod invece di forzare la mano: girare su una build non validata può far crashare il gioco.
- **"Continuo a vincere gare che non ho mai corso"** - in **Settings** è attivo **Race simulation (debug)**, la simulazione di gara, e finché lo è nella barra in alto resta una targhetta **SIM**. Inventa un risultato in pochi secondi per poter provare la progressione della carriera, e salta del tutto la guida.
- **"Un round dice che si corre altrove e mi sembra chiuso"** - la targhetta **swapped** non è un lucchetto. Il round si corre, su un circuito che possiedi, perché quello a calendario appartiene a un pacchetto che non hai. Un round chiuso dice invece **Requires DLC**.
- **"L'app mi copre la finestra del gioco"** - è la modalità di gestione, ed è il motivo per cui AMS2 deve girare in finestra senza bordi. Si fa da parte da sola quando parte una gara.

## Vedi anche

- [Requisiti e compatibilità](IT-Requirements-And-Compatibility)
- [Installazione](IT-Installing)
- [Agganciarsi ad AMS2](IT-Linking-With-AMS2)
- [Impostazioni obbligatorie di AMS2](IT-Required-AMS2-Settings)
- [Creare il tuo pilota](IT-Creating-Your-Driver)
- [La gara di calibrazione](IT-The-Calibration-Race)
- [La tua prima gara, dall'inizio alla fine](IT-Your-First-Race-Start-To-Finish)
- [Glossario](IT-Glossary)
- [La scala e l'accesso alle serie](IT-The-Ladder-And-Series-Access)
- [Dove vive il tuo salvataggio](IT-Where-Your-Save-Lives)
- [Limiti noti](IT-Known-Limitations)

---

[English](What-Is-Zero-To-Apex) · [Español](ES-What-Is-Zero-To-Apex) · [Português](PT-What-Is-Zero-To-Apex) · **Italiano** · [Deutsch](DE-What-Is-Zero-To-Apex) · [Français](FR-What-Is-Zero-To-Apex) · [Русский](RU-What-Is-Zero-To-Apex) · [한국어](KO-What-Is-Zero-To-Apex)

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
