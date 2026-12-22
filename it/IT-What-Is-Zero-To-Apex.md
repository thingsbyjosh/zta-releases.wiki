# Che cos'è Zero to Apex

Zero to Apex è un modo carriera per Automobilista 2: un'app a parte che gira di fianco al gioco, ti fa partire senza contratto e con zero reputazione, e ti fa guadagnare ogni singolo passo. La prima schermata della procedura guidata lo definisce *A living career layer for Automobilista 2*, uno strato di carriera vivo per Automobilista 2.

## Che cosa aggiunge, e che cosa lascia stare

AMS2 ha già le auto, i circuiti e le corse. Quello che non ha è un motivo per iscriversi a una gara piuttosto che a un'altra. È la parte che aggiunge Zero to Apex:

- Un calendario che va solo avanti. **Gara** (la scheda del calendario) distende la stagione giorno per giorno sotto **Orologio continuo · gestisci la tua agenda**, e una data che ti sei lasciato alle spalle resta alle spalle.
- I contratti. Le squadre ti offrono un sedile, lo firmi o lo rifiuti in **Paddock**, e o centri quello che la squadra si aspetta o no.
- I soldi. Ogni gara ha una quota d'iscrizione e un premio, e puoi chiudere la stagione più povero di come l'hai aperta.
- Una scala di sette livelli, da **Karting e Club** fino a **Ufficiale**, e le condizioni che decidono quali serie ti lasciano entrare.
- Un paddock che si muove da solo. I piloti IA hanno contratti, cambiano squadra, si ritirano e vengono promossi che tu stia guardando o no.

La guida resta intatta. Ogni gara è una normale gara di AMS2, nel tuo gioco, con il tuo volante, i tuoi aiuti e il tuo assetto. L'app scrive la gara dentro il Custom Race del gioco al posto tuo, si toglie di mezzo e rilegge il risultato quando hai finito.

## Un weekend di gara, dall'inizio alla fine

Prima di tutto questo c'è una gara sola. In una carriera nuova **Gara** non ha nessun calendario dentro: la scheda contiene una sola **Gara di calibrazione**, la gara di misura, con auto e circuito già scelti e un unico pulsante, **Inizia la calibrazione**. Corrila e il calendario compare.

1. Apri **Gara**. I round sono raggruppati per giornata. Ogni card porta la classe, il circuito, la lunghezza, la dimensione della griglia e una targhetta dorata **PREMIO** con il premio; una card chiusa dice che cosa le serve, con formule come **Richiede superlicenza** o **Richiede DLC**. Premi **ENTRA →**.
2. La schermata pre-gara mette un prezzo sul weekend. **DURATA GARA** ti lascia accorciare la distanza, il pannello dei costi mostra il **costo totale stimato della gara**, e tu scegli l'auto: una da **IL TUO GARAGE** oppure una fra quelle **DISPONIBILI PER QUESTO EVENTO**, disponibili per l'evento, che puoi comprare con **COMPRA** o noleggiare con **NOLEGGIA**. **CORRI CON QUESTA AUTO** fa partire tutto.
3. L'app scrive la gara nel Custom Race di AMS2, si fa da parte da sola e ti dice **Passa ad Automobilista 2 per guidare. Il tuo risultato comparirà qui una volta chiusa la gara.**
4. Guidi in AMS2, fino in fondo.
5. Quando il mod ha registrato la gara l'app dice **Gara chiusa**: *Il tuo risultato è pronto. Esci dalla gara in Automobilista 2 per tornare al menu principale, e lo vedrai qui.* Esci dalla sessione in AMS2 fino al menu principale del gioco, e si apre qui. Tagliare il traguardo non basta: la schermata dei risultati aspetta che tu sia tornato al menu principale di AMS2.
6. Si aprono i **Risultati**: la tua posizione d'arrivo, i soldi spiegati riga per riga e le schede **ELO**, **REP** ed **EXP** che dicono che cosa ha fatto quella gara alla tua carriera.

Una giornata può contenere più di un round, e quando succede il calendario ci stampa sopra **Una gara al giorno**: se entri in una, l'altra diventa un ritiro. Tutto il resto — riparazioni, pagamenti degli sponsor, classifiche, l'umore della squadra nei tuoi confronti — si sistema a partire da quel risultato senza che tu faccia niente.

## Due programmi, una carriera

L'app non sostituisce AMS2 e senza AMS2 non funziona. Premi **Gioca** e lancia il gioco tramite Steam e ci si aggancia. Non può agganciarsi a un gioco già aperto: in quel caso il pulsante diventa **Riavvia AMS2**, e premendolo ti spiega il perché — *Windows only reads the overlay file when the game starts, so it has to be restarted. Any race in progress will be lost.*, cioè Windows legge il file del mod solo all'avvio del gioco, quindi il gioco va riavviato e qualsiasi gara in corso andrà persa — e si trasforma in **Sì, chiudi e riavvia**. Quindi AMS2 si avvia dall'app, non da Steam.

Dentro AMS2 due cose devono essere a posto, e l'app le controlla entrambe. Il gioco deve girare in finestra senza bordi, perché l'app copre la finestra del gioco mentre gestisci la carriera. E **Shared Memory** deve stare su **Project CARS 2** nelle opzioni del gioco: senza, per dirla con l'avviso, *the mod can't read results or settle your races*, il mod non può leggere i risultati né registrare le tue gare.

La prima volta che la apri, una procedura in cinque passi sceglie la lingua, trova l'installazione e la cartella utente del gioco, controlla la modalità di visualizzazione, si offre di costruire le foto delle auto e le mappe dei circuiti dalla tua copia del gioco, e si chiude su **La tua carriera**. Le immagini sono il passo lento, ed è l'unico che puoi saltare: l'app lavora con dei segnaposto finché non le generi, e **Impostazioni** → **Asset di gioco** le fa più tardi con **Rigenera**.

Per mettere in pista i tuoi rivali, il mod scrive griglie IA tutte sue nella cartella utente di AMS2, facendo prima una copia di sicurezza di eventuali file già presenti. **Ripristina originali**, in basso a sinistra nella schermata **Gioca**, rimette i tuoi e toglie quelli del mod — chiudi prima AMS2, perché il gioco tiene quei file aperti mentre gira. Quando i piloti cambiano sedile l'app ricarica le griglie nel gioco in esecuzione; solo se non ci riesce mostra un avviso con un pulsante **Riavvia AMS2 ora**.

La tua carriera non è dentro il salvataggio di AMS2. Vive in una cartella sua, `%LOCALAPPDATA%\ZeroToApex`, ed è il motivo per cui aggiornare il gioco non mette a rischio i tuoi progressi. Puoi tenere più carriere in parallelo: **Impostazioni** → **Profili** ne tiene una per profilo, in modalità **Carriera** o in **Sandbox**, che l'app descrive così: *everything unlocked from the start plus 10,000,000 CR. No calibration race.* — tutto sbloccato fin dall'inizio più 10.000.000 di crediti, e niente gara di calibrazione.

## L'app, scheda per scheda

In cima alla finestra corrono dodici schede, più l'ingranaggio **Impostazioni**, in quest'ordine.

| Scheda | A che cosa serve |
|---|---|
| [Hub](IT-Hub) | La carriera a colpo d'occhio: contratti, crediti, rating, che cosa sta arrivando. |
| [Race](IT-Race) | Il calendario generale. È da qui che partono le gare. |
| [Tree](IT-Tree) | Tutta la scala in un'unica griglia, disciplina per disciplina, con quello che pretende ogni serie ancora chiusa. |
| [Championships](IT-Championships) | I campionati a cui sei iscritto, quelli a cui potresti iscriverti e le classifiche. |
| [Tempi di gara](IT-Times) | Tutte le gare che hai corso, con griglia completa e tempi sul giro. |
| [Paddock](IT-Paddock) | Le offerte, chi guida dove e fino a quando, e a chi sei legato. Quattro sotto-schede: **Offerte**, **Cercasi pilota**, **I miei contratti**, **Il paddock**. |
| [Sponsors](IT-Sponsors) | Le tue carte sponsor: quelle che pagano e quelle in panchina. |
| [Memories](IT-Memories) | Le epoche storiche. Ci entri quando possiedi un'auto di quel periodo. |
| [Profile](IT-Profile) | Il tuo palmarès completo: fascia di rating, posizione mondiale, arco di carriera, licenze di guida e superlicenze. |
| [Inbox](IT-Inbox) | La posta di Atenea, il tuo manager, più offerte, rinnovi e interviste. |
| [Garage](IT-Garage) | Le auto che possiedi. Un sedile di squadra ti presta un'auto; possederne una ti permette di iscriverti per conto tuo. |
| [Skins](IT-Skins) | Le livree per le tue auto e i pacchetti che puoi installare nel gioco. |
| [Settings](IT-Settings) | Difficoltà, preferenze dell'app, profili, file e immagini del gioco, il tuo account e il registro di supporto. |

Non c'è nessuna scheda Market: offerte, sedili aperti, rinnovi e inviti stanno tutti in **Paddock**.

Alcune schermate non sono schede e si affacciano solo quando arriva il momento: [La schermata di pre-gara](IT-Pre-Race) prima di scendere in pista, [I provini](IT-Tryouts) quando una squadra vuole prima vederti guidare, [Il negozio degli sponsor](IT-Card-Shop) dopo un podio e [Il cambio di stagione](IT-Season-Rollover) a fine dicembre.

## Rating e reputazione

La carriera gira su due numeri distinti, ed è qui che si incaglia la maggior parte dei nuovi.

Il tuo **Rating** è il tuo livello sportivo. Parte da 1250, ha sempre quattro cifre e si muove in base a chi ti lasci dietro. La tua **Reputation** è quanto sei conosciuto, contata in punti. Parte da 0, resta piccola a lungo e si muove in base a dove arrivi e a che cosa dici alla stampa.

Sotto il tuo nome, nell'angolo in alto a destra, c'è **RATING** con un numero di quattro cifre: il tuo livello sportivo. I punti reputazione sono un numero a parte, mostrato come **REP** su **Risultati**.

## Che cosa non fa

Non guida al posto tuo e non decide la tua gara. Ogni risultato che registra è un risultato che hai prodotto tu in AMS2.

Non ti regala contenuti che non possiedi. Un round le cui auto richiedono un pacchetto che non hai comprato resta chiuso e dice **Richiede DLC**, con il nome del pacchetto accanto. Un round il cui *circuito* appartiene a un pacchetto che non hai non viene chiuso: si sposta su un circuito che possiedi e porta la targhetta **sostituito**, e passandoci sopra il puntatore ti dice su quale circuito si sarebbe corso e a quale pacchetto appartiene. **Impostazioni** → **Contenuti e DLC** elenca quello che ha trovato nella tua installazione.

Non tocca le auto, i circuiti o la fisica del gioco. Quello che aggiunge alle cartelle di AMS2 sono le sue griglie IA, più l'impostazione di visualizzazione se gli hai chiesto tu di sistemarla — e di entrambe tiene una copia di sicurezza. **Ripristina originali** restituisce le griglie.

## Se qualcosa sembra sbagliato

- **"Ho tagliato il traguardo e l'app aspetta ancora"** - se dice **Gara chiusa**, esci dalla sessione in AMS2 e torna al menu principale del gioco: la schermata dei risultati si apre lì. Se non registra proprio niente, controlla **Shared Memory** nelle opzioni di AMS2. Deve dire **Project CARS 2**, e dopo averlo cambiato il gioco va riavviato.
- **"Ho avviato AMS2 da Steam e l'app non si aggancia"** - non può agganciarsi a un gioco che era già in esecuzione. Il pulsante diventa **Riavvia AMS2**; premilo due volte e chiude AMS2 e lo riavvia per te. La prossima volta parti da **Gioca** nell'app.
- **«I piloti in pista non sono quelli che l'app aveva elencato»** - l'app di norma ricarica le griglie modificate nel gioco in esecuzione. Se non ci riesce, mostra un avviso con un pulsante **Riavvia AMS2 ora**; premilo.
- **"L'app dice che la mia versione di AMS2 non è supportata"** - un aggiornamento del gioco è arrivato prima di un aggiornamento del mod. Cerca un aggiornamento del mod invece di forzare la mano: girare su una build non validata può far crashare il gioco.
- **"Continuo a vincere gare che non ho mai corso"** - in **Impostazioni** è attivo **Simulazione di gara (debug)**, e finché lo è nella barra in alto resta una targhetta **SIM**. Inventa un risultato in pochi secondi per poter provare la progressione della carriera, e salta del tutto la guida.
- **"Un round dice che si corre altrove e mi sembra chiuso"** - la targhetta **sostituito** non è un lucchetto. Il round si corre, su un circuito che possiedi, perché quello a calendario appartiene a un pacchetto che non hai. Un round chiuso dice invece **Richiede DLC**.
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

_Zero to Apex 0.8.3 - page reviewed 2026-12-22._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
