# L'orologio e il calendario

La tua carriera scorre su un calendario con date reali, e la data si muove solo quando la muovi tu.

## Dove vive la data

Il calendario è **Race** (la scheda del calendario). L'intestazione riporta **Real series · Calendar** con la riga **Continuous clock · manage your schedule**, e la targhetta a destra mostra oggi: giorno della settimana, data e anno. Clicca quella targhetta e l'elenco torna a scorrere su oggi; la barra colorata con l'etichetta **TODAY** segna lo stesso punto nell'elenco. **Hub** (la scheda iniziale) ripete la data accanto a **Next races**.

Le date sono date vere. Gli anni bisestili esistono, ogni round cade in un giorno della settimana reale e, quando la stagione cambia, ogni round conserva la sua posizione nel mese e non il suo numero: una gara della terza domenica di giugno resta la terza domenica di giugno anche l'anno dopo, pur essendo una data diversa.

L'elenco è raggruppato per giornata, dalla più vecchia, con giorno e mese nella colonna di sinistra. Le giornate passate stanno sopra **TODAY**, in ombra. In fondo, dopo un separatore **SEASON {{year}}**, trovi un'anteprima dei primi round dell'anno successivo, ciascuno con il distintivo **NEXT SEASON**; sono in ombra e non si possono cliccare.

## L'orologio lo muovi solo tu

Il tempo reale non tocca la data della tua carriera. Lascia l'app aperta per una settimana e al ritorno sarà ancora lo stesso giorno. Due cose la muovono: correre e saltare.

Portare a termine un round sposta la data al giorno di quel round. Se il round che corri è settimane più avanti rispetto a dove eri, l'orologio salta quelle settimane insieme a te, e vale tutto quello che si dice qui sotto sulle gare saltate.

Tutto il resto passa dalla stessa finestra, **Jump forward in time**, a cui si arriva da:

| Comando | Dove | Dove ti porta |
|---|---|---|
| **NEXT AVAILABLE** | intestazione di **Race**, e **Hub** quando sei iscritto a qualcosa | la prossima gara a cui potresti davvero iscriverti, oppure il primo giorno della decision week, se viene prima |
| **NEXT ENROLLED** | intestazione di **Race** | il prossimo round di una serie in cui sei già dentro |
| **GO TO DATE** | intestazione di **Race**, dopo i selettori giorno / mese / anno | la prima gara alla data scelta o successiva |
| **Jump to year {{year}}** | **Race**, quando scorri vicino alla fine dell'elenco | il primo round di quella stagione |
| **GO TO NEXT EVENT** | una scheda **SEASON RESULT** | il prossimo round di quel campionato |
| **Go to next event of this championship** | **Season end** | lo stesso |

L'orologio non torna mai indietro. Non esiste un comando che ti porti a ieri, il selettore dell'anno parte dall'anno in corso e arriva a otto anni avanti, e gli elenchi di mesi e giorni si accorciano perché tu non possa scegliere un giorno già passato. Se riesci comunque a impostarne uno, **GO TO DATE** si spegne e te lo dice: *Pick a date in the future, not one that already passed.*

Due dettagli su **GO TO DATE** che è facile farsi sfuggire. Scegliere una data, da sola, non fa niente: la finestra la apre solo il pulsante, quindi puoi cambiare idea nei selettori quante volte vuoi. E la data che scegli è un pavimento, non una destinazione: se quel giorno non c'è nessuna gara, atterri sulla prima gara a cui puoi partecipare dopo di essa. La finestra indica sempre il giorno su cui atterrerai davvero, quindi leggi quella riga invece di darlo per scontato.

Dove atterri è l'inizio del weekend di gara, non il giorno della gara. Un round **Karting & Club** ti fa atterrare il giorno di gara; un weekend **Professional** o **Works** ti fa atterrare due giorni prima. È voluto: arrivi in tempo per iscriverti, non la mattina di una gara che hai già perso. Un salto sposta sempre l'orologio di almeno un giorno e mai oltre il giorno di gara, quindi un weekend già cominciato ti lascia comunque dentro.

## La finestra del salto, riga per riga

Servono due clic, ed è voluto. La prima schermata ti dice quanto costa il salto, e solo la seconda muove qualcosa.

La prima riga è sempre **You'll land on {{weekday}}, {{date}} {{year}}.** Sotto, quando è il caso:

- **That crosses into a new season.** Il cambio d'anno e tutto quello che comporta avviene dentro questo salto. Vedi [Il cambio di stagione](IT-Season-Rollover).
- **You will jump over the decision week of {{date}}, when the seats up for grabs are settled. It gets decided without you.** La settimana si risolve comunque alla data prevista; semplicemente ne leggerai il risultato all'arrivo.
- **Races you'll miss**, un blocco rosso che elenca ogni round che salteresti, raggruppato per classe, ciascuno con la sua serie, il circuito e la data.

Se non salteresti niente, ottieni invece **Between now and then you're not enrolled in anything. Nothing lost by jumping there.**

**Continue** ti porta a **Jump to {{weekday}}, {{date}} {{year}}? This can't be undone.** e **Confirm jump** è il clic che muove l'orologio. **Back** riporta alla prima schermata.

Due cose può dire al posto di tutto questo. **There's no race ahead to jump to right now.** significa che non è stato trovato niente: per **NEXT ENROLLED** di solito vuol dire che non sei iscritto proprio a nulla, per **NEXT AVAILABLE** che davanti a te non è rimasta né una gara né una decision week. **The jump didn't go through. Try again.** è un comando fallito, non una regola: ripremi il pulsante.

## Quanto costa una gara saltata

L'avviso lo dice chiaro: *These races will count as a no-show. Each one means a DNF in the standings, a hit to your reputation and a contract penalty. Miss enough and you risk losing your seat before the season ends.*

Quello che succede sotto è che il round si corre senza di te. I piloti IA lo disputano, la tabella del campionato incassa i suoi punti, e tu vieni iscritto all'ultimo posto senza punti, marcato **DNF**. Quel round è andato; non c'è modo di tornarci.

Il resto dipende da se dietro quel sedile c'è un contratto. Un round che ti spettava per contratto ti abbassa anche il Rating e pesa contro di te nel bilancio stagionale con la squadra, e quando ne hai accumulati abbastanza il contratto si straccia da solo, il che costa in più punti reputazione e una penale di rescissione. Un round a cui ti eri iscritto con i tuoi soldi ti costa la classifica e nient'altro.

In quell'avviso c'è una parola da correggere, perché è lo stesso equivoco che l'app fa nel suo angolo in alto a destra. Il numero che un'assenza sposta gara dopo gara è il tuo **Rating**, quello a quattro cifre. L'angolo dell'app mostra quel numero a quattro cifre sotto l'etichetta **REP**, e quell'etichetta è sbagliata: è il tuo Rating, non i tuoi punti reputazione. Verrà corretta. I tuoi punti reputazione sono il numero piccolo in **Market** (la scheda del mercato) sotto **REPUTATION**, e l'unica cosa qui che li tocca è la rottura di un contratto. [Glossario](IT-Glossary) spiega la differenza per intero.

## Una gara al giorno, e cosa vuol dire «giorno»

Quando una giornata contiene più di una scheda, la colonna del giorno dice **One race per day**. Vuol dire esattamente quello, e mostra i denti: se ne corri una, l'altra diventa un **DNF**.

Ma un round non occupa solo il suo giorno di gara. Occupa il suo weekend, e quanta parte di weekend si prenda dipende da quanto in alto sta la serie sulla scala, non da che vetture sono. **Paddock** (la scheda del paddock) stampa **TIER {{n}}** su ogni serie e **Tree** dà il nome agli stessi sette gradini: è lì che controlli in quale riga cade un campionato.

| Dove sta la serie | Giorni che occupa |
|---|---|
| **Karting & Club** | solo il giorno di gara |
| Da **Grassroots** a **International** | il giorno prima e il giorno di gara |
| **Professional** e **Works** | il giorno di gara e i due precedenti |
| Qualsiasi round che dura oltre 24 ore | quasi tutta la settimana intorno, a prescindere dal tier |

Quindi due gare in giorni diversi possono comunque accavallarsi, ed è la ragione più comune per cui salta fuori un conflitto dove non te lo aspettavi. L'unica eccezione nell'altra direzione: due round sullo stesso circuito nello stesso giorno restano aperti tutti e due se gli orari di partenza sono abbastanza distanti da permetterti di farli entrambi. Circuiti diversi nello stesso giorno non funzionano mai, per quanto distanti siano gli orari: non puoi essere in due posti.

Tutto questo lo vedi in tre modi. I round che si accavallano portano la targhetta ambra **Clash**, l'intestazione li conta sotto **YOUR COMMITMENTS** come **{{enrolled}} enrolled · {{clashes}} clashes**, e cliccare un round in conflitto ti ferma con **Schedule conflict**: *You already have {{series}} that day. Racing this will mark that race as a DNF. Continue?* Le tue scelte sono **Race anyway** o **Cancel**. Finché non scegli, non si perde niente.

Dopo che hai corso, gli altri round di quella giornata su altri circuiti passano a **Elsewhere** per il resto della giornata. E non tornano: sposta l'orologio e te li sei semplicemente lasciati alle spalle. Un secondo round sullo **stesso** circuito resta accessibile se il suo orario di partenza lascia spazio dopo quello che hai corso.

I round storici stanno fuori da tutto questo. Portano la scritta **Free time · no clock**: non spostano la data, non si accavallano mai con niente e niente si accavalla con loro, quindi un round d'epoca può stare nello stesso weekend di uno reale senza costarti nulla. Vedi [Memories](IT-Memories).

## I contratti e il tuo calendario

Firmare ti iscrive all'intera stagione di quella serie, con la quota d'iscrizione a carico della squadra. Ogni suo round compare sul tuo calendario marcato **Enrolled**, e ognuno di essi è ormai una gara a cui sei atteso.

Il punto su cui la gente casca, però, è quale stagione. **Paddock** lo dice nella sua intestazione: **Signing for {{year}}**. Firma durante la finestra di mercato e quell'anno è il successivo, quindi il giorno della firma sul calendario non atterra niente: i round arrivano quando l'orologio supera il 31 dicembre. Solo un accordo per la stagione in cui sei già ti iscrive sul momento.

Un'offerta la cui stagione si sovrappone a una stagione in cui sei già dentro porta la targhetta ⚠ **Calendar conflict**, e passandoci sopra vengono elencate: **Clashes with: {{list}}**. Legge tutta la stagione e non solo il round successivo, quindi un incrocio che non si verifica fino ad agosto è già segnalato a febbraio. Viene disegnata in **Market**, non sulla scheda di un sedile in **Paddock**, ed è nascosta solo sulle offerte che hai già rifiutato: un'offerta corteggiata o bloccata dal rating la mostra comunque, solo in ombra insieme al resto della scheda.

La targhetta ha un punto cieco, ed è proprio quello che conta. Soppesa l'offerta contro i round che ti restano **quest'anno**. Firma a settembre e la stagione è già quasi tutta alle spalle; firma in decision week e non c'è quasi più niente con cui accavallarsi, e comunque l'accordo è per l'anno dopo. Perciò un'offerta firmata nella finestra può risultare pulita e consegnarti lo stesso un'agenda piena di conflitti a marzo. Prima di firmare durante la finestra, apri ciascuna serie in **Championships** (la scheda dei campionati) e confronta le date dei round elencate sotto **THE SEASON**.

Non c'è nessun tetto al numero di contratti che puoi tenere, a meno che uno di loro sia in esclusiva. Quattro contratti sono quattro calendari completi sovrapposti, e nessuna finestra di dialogo ti impedirà di metterli insieme uno alla volta: ogni firma controlla solo le stagioni che avevi già. Se dopo il quarto l'agenda sembra impossibile, quell'agenda l'hai costruita tu; le vie d'uscita sono una stagione di DNF oppure stracciare qualcosa.

E stracciare qualcosa non libera l'agenda. Rompere un contratto ti toglie il sedile, lo stipendio e la squadra, e ti addebita la penale di rescissione e il colpo alla reputazione, ma l'iscrizione resta. Quei round continuano a comparire come **Enrolled** per il resto della stagione, e saltarli scrive comunque un **DNF** nella classifica di quel campionato. Quello che non fanno più è danneggiare il tuo Rating o costarti un sedile che ormai non hai.

A liberarla è il cambio d'anno. Al passaggio di stagione tornano iscritte solo le serie sotto contratto con una stagione ancora da correre, con l'iscrizione coperta. Tutto quello che stavi correndo con i tuoi soldi comincia l'anno nuovo fuori dal tuo calendario, e ci rientri iscrivendoti a una gara.

## Preseason e le date di mercato

La colonna delle giornate porta anche le date proprie del mercato, perché sono giorni in cui potresti dover essere presente pur non essendoci nessuna gara.

Il 1º settembre ha una riga sola, marcata **Paddock open**: da quel giorno la finestra di mercato è aperta. La finestra in sé non viene disegnata giorno per giorno — tre mesi e mezzo di righe vuote seppellirebbero il calendario — quindi quella riga è tutto quello che ne vedi.

La decision week invece è disegnata giorno per giorno, perché sono i giorni che decidono la tua prossima stagione. Comincia il 15 dicembre, e ogni giornata da lì a fine anno riporta **Teams are deciding**. È leggerla come una «settimana» che frega la gente: non si ferma dopo sette giorni, arriva fino al 31 dicembre.

La tua prima stagione, prima di tutto questo, corre un ciclo compresso tutto suo. La finestra è aperta dal primo giorno, quindi il 1º gennaio riporta **Paddock open**, e una decision week di sette giorni parte dal 15 febbraio. Quella sì che si chiude dopo sette giorni, e le date ordinarie del 1º settembre e del 15 dicembre restano comunque più avanti nello stesso anno.

**NEXT AVAILABLE** tratta il primo giorno di una decision week come una destinazione a pieno titolo, quindi se cade prima della prossima gara a cui puoi iscriverti, il salto si ferma lì. Senza un sedile quella è l'unica data dell'anno per cui vale la pena esserci, ed è questo a impedire al salto di volarci sopra fino a gennaio.

Le offerte invecchiano mentre l'orologio si muove, e un salto le invecchia tutte in un colpo. Una scheda offerta dice **Expires in {{n}} wk** e la sua mail dice **{{n}} weeks to reply**; oltre quel termine diventa **Offer expired**, con il motivo scritto per esteso — *The time to reply ran out, so this seat is no longer yours to take*, oppure *This offer belongs to a transfer window that has already closed*. Saltare quattro mesi in avanti per arrivare a una gara significa anche saltare oltre ogni offerta aperta che hai sulla scrivania. Vedi [Il mercato piloti](IT-The-Driver-Market) e [Paddock](IT-Paddock).

Superare il 31 dicembre esegue sempre il cambio di stagione, sul posto, una volta per ogni anno attraversato. Non c'è modo di andare oltre e sistemarlo dopo. Vedi [Il cambio di stagione](IT-Season-Rollover).

## Gli eventi speciali corrono su un altro orologio

L'orologio della carriera è tuo. Gli **Special events** corrono sul tempo del mondo reale, preso dai nostri server: per questo le loro schede contano in giorni veri — **STARTS IN {{count}} DAYS**, **LIVE · {{count}} DAYS**, **FINISHED** — ed è per questo che far avanzare la carriera di sei mesi non ne apre né ne chiude neanche uno. E siccome la finestra arriva dal server e non dalla tua macchina, un orologio del PC sbagliato non apre un evento in anticipo né lo chiude in ritardo, e il conto alla rovescia continua a girare correttamente anche giocando offline. Vedi [Gli eventi speciali](IT-Special-Events).

## Se qualcosa non torna

- **«Ho rescisso il contratto e le gare stanno ancora sul mio calendario»** - funziona così. Rompere un contratto toglie il sedile, non l'iscrizione; quei round restano **Enrolled** fino al cambio d'anno. Saltarli scrive comunque un **DNF** in classifica, anche se non tocca più il tuo Rating.
- **«Il mercato non mi ha mai avvertito che il calendario si sarebbe accavallato»** - la targhetta ⚠ **Calendar conflict** soppesa l'offerta contro le gare che ti restano quest'anno, e un accordo firmato nella finestra di mercato è per l'anno prossimo. A settembre e a dicembre non è rimasto quasi niente con cui accavallarsi, quindi la targhetta tace e i conflitti vengono a galla a marzo. Confronta le date dei round sotto **THE SEASON** in **Championships** prima di firmare.
- **«Ho preso un DNF per una gara a cui non mi ero mai iscritto»** - ci eri iscritto. Un contratto ti iscrive all'intera stagione di quella serie, e l'iscrizione sopravvive al contratto.
- **«Ho firmato e sul calendario non è comparso niente»** - controlla **Signing for {{year}}** nell'intestazione di **Paddock**. Un accordo di finestra è per la stagione successiva; i suoi round arrivano quando l'orologio supera il 31 dicembre.
- **«Due gare nello stesso giorno e una è diventata un DNF»** - una gara al giorno, e un round occupa tutto il suo weekend, non solo la sua data. La finestra **Schedule conflict** ti aveva detto a quale gara stavi rinunciando prima che confermassi.
- **«Queste due sono a giorni di distanza e l'app parla comunque di conflitto»** - più in alto sta la serie sulla scala, più weekend si prende. Un round **Professional** o **Works** occupa il giorno di gara e i due precedenti, e un round che dura oltre 24 ore occupa quasi tutta la settimana.
- **«Ho firmato quattro accordi e adesso ogni weekend è un conflitto»** - niente limita quanti contratti puoi tenere, a meno che uno sia in esclusiva, e ogni firma controlla solo le stagioni che avevi già. Confronta i calendari da solo prima di firmare il successivo.
- **«La decision week sta ancora andando ed è quasi gennaio»** - quella di dicembre va dal 15 dicembre alla fine dell'anno, non per sette giorni. Solo la settimana del 15 febbraio della tua prima stagione si chiude dopo sette giorni.
- **«Sono saltato alla gara successiva e sono tornato senza un sedile»** - l'elenco **Races you'll miss** sulla prima schermata del salto è quello che costa quel salto. Abbastanza round saltati sotto contratto chiudono il contratto da soli.
- **«Ho scelto una data e non è successo niente»** - i selettori non fanno saltare. Lo fa **GO TO DATE**, che resta spento finché la data non è completa e nel futuro.
- **«GO TO DATE mi ha portato da un'altra parte»** - la data è un pavimento. Se quel giorno non c'è nessuna gara atterri sulla prima successiva, e la finestra ti dice quel giorno prima che tu confermi.
- **«NEXT ENROLLED dice che non c'è nessuna gara davanti»** - non hai nessuna iscrizione con un round ancora da correre. Usa **NEXT AVAILABLE**, che guarda tutto quello a cui potresti iscriverti.
- **«Il mio campionato è sparito il 1º gennaio»** - passano all'anno nuovo solo le serie sotto contratto con una stagione ancora da correre. Una serie a cui ti iscrivevi con i tuoi soldi comincia l'anno fuori dal calendario; iscriviti a una delle sue gare e ci sei di nuovo dentro.
- **«L'evento dice tre giorni alla fine ma la mia carriera è ad agosto»** - gli eventi speciali corrono sul tempo reale, non su quello della carriera. La data della tua carriera non ha alcun effetto sulle loro finestre.

## Vedi anche

- [Race](IT-Race)
- [Hub](IT-Hub)
- [Contratti](IT-Contracts)
- [Il mercato piloti](IT-The-Driver-Market)
- [Paddock](IT-Paddock)
- [Il cambio di stagione](IT-Season-Rollover)
- [Championships](IT-Championships)
- [Memories](IT-Memories)
- [Gli eventi speciali](IT-Special-Events)
- [Glossario](IT-Glossary)

---

[English](The-Clock-And-The-Calendar) · [Español](ES-The-Clock-And-The-Calendar) · [Português](PT-The-Clock-And-The-Calendar) · **Italiano** · [Deutsch](DE-The-Clock-And-The-Calendar) · [Français](FR-The-Clock-And-The-Calendar) · [Русский](RU-The-Clock-And-The-Calendar) · [한국어](KO-The-Clock-And-The-Calendar)

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
