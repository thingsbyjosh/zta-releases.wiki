# Difficoltà e IA adattiva

Il livello di IA con cui parte ogni gara: da dove esce quel numero, che cosa lo muove da solo e come riprenderne il comando.

> L'app non è tradotta in italiano: nomi di schermate, schede e pulsanti restano quelli che vedi a video, in inglese. Qui li trovi in grassetto, spiegati la prima volta che compaiono.

## Un numero solo, fra 70 e 120

Tutta questa pagina parla di una cifra sola: la forza dell'IA che il mod scrive nella tua gara. Va da 70 a 120 — è la scala del cursore di calibrazione, ed è quella su cui è disegnata ogni riga di **Difficulty by category**, il pannello della difficoltà categoria per categoria. Fuori da quell'intervallo il mod non scrive mai nulla.

Si decide in **Settings** (le impostazioni) → **Difficulty**. Il sottotitolo del blocco annuncia che serve a fissare il livello di sfida complessivo, e dentro ci sono sei schede: **Easy**, **Medium**, **Hard**, **Extreme**, **Adaptive** e **Fixed**.

Il numero con cui una gara è davvero partita puoi sempre verificarlo, senza fidarti di una riga di questa pagina. Mentre il mod prepara la gara, il pannello che disegna sopra al gioco riporta **AI DIFFICULTY** con la cifra, e subito dopo il valore di aggressività come `agr`. E in **Settings** → **Support** → **Activity log** → **View log** si apre la cartella dove finiscono i registri: ogni cambio di difficoltà è annotato lì, con la categoria, il numero prima e il numero dopo.

## Le sei modalità

| Scheda | Chi fissa il numero | Dove finisce |
|---|---|---|
| **Easy** | Il livello della serie in cui entri | fra 70 e 80 |
| **Medium** | Il livello della serie in cui entri | fra 80 e 90 |
| **Hard** | Il livello della serie in cui entri | fra 90 e 100 |
| **Extreme** | Il livello della serie in cui entri | fra 100 e 120 |
| **Adaptive** | Il tuo passo, tenuto per categoria | fra 70 e 120 |
| **Fixed** | Tu | fra 70 e 120 |

I quattro preset sono una rampa dentro la propria fascia. Una serie di livello 1 prende il fondo della fascia, una di livello 7 la cima, e i livelli intermedi si distribuiscono in modo regolare. Il livello che conta è quello della serie, non il tuo: è il **TIER N** stampato su una serie in **Paddock** (la schermata dei team e dei sedili), e sono i livelli da **L1** a **L7** di **Tree** (l'albero delle categorie). L'anno di calendario non c'entra nulla, quindi un preset non diventa più duro perché è finita una stagione. Diventa più duro quando corri più in alto nella scala.

Questo spiega anche il pavimento contro cui sbatte tanta gente. **Medium** parte da 80 e sotto non scende, perché 80 è il fondo della sua fascia. Il preset che va sotto 80 è **Easy**. **Adaptive** e **Fixed** arrivano entrambe a 70.

**Fixed** è quella che ignora tutto il resto. Selezionala e la scheda apre un cursore, che parte da 90: il valore su cui lo lasci è quello con cui gira ogni gara, lo stesso numero in un monomarca per esordienti e in un prototipo ufficiale, qualunque risultato tu faccia.

Una cosa le schede la promettono più del dovuto. Le descrizioni dei preset parlano di aiuti, danni e penalità — IA morbida, tutti gli aiuti, nessun danno; IA al massimo, nessun aiuto, danni pieni e penalità severe. La modalità scrive solo il numero dell'IA. Aiuti, danni e penalità restano esattamente dove li hai messi nelle opzioni di AMS2, in tutte le modalità.

## La difficoltà adattiva

**Adaptive** è la modalità su cui resta un profilo nuovo dopo la gara di calibrazione, ed è l'unica che impara.

### Non è un numero, è uno per categoria

La cifra grande sulla scheda **Adaptive** è il tuo livello: la media delle categorie che hai davvero corso, una categoria un voto, più il tuo **Manual trim**, la correzione manuale. La scheda lo dice apertamente: il tuo livello è la media fra le tue categorie.

Il numero con cui gira una gara è invece quello di quella categoria, più la stessa correzione. Le due cifre quindi non coincidono quasi mai, ed è il motivo abituale per cui app e gioco sembrano non andare d'accordo.

Passa il puntatore sopra al numero grande e si apre **BY CATEGORY**, una riga per categoria: il suo numero, quanto dista dal tuo livello e su quante gare si regge. **See more** apre **Difficulty by category**, il pannello completo, con ogni categoria disegnata sulla stessa scala da 70 a 120 e una tacca a segnare il tuo livello, così vedi al volo quali stanno in alto e quali in basso.

Una categoria che non hai mai corso non ha un numero suo. Prende in prestito il tuo livello. Nella tendina **BY CATEGORY** la sua riga riporta «dalla comunità · mai corsa» al posto del conteggio delle gare; in **Difficulty by category** è marcata **SEEDED** e la cifra porta una `≈`. Corrila una volta e comincia a tenersi la sua.

Qualche categoria parte volutamente spostata, perché l'IA del gioco è notoriamente morbida o dura lì e abbastanza gare condivise l'hanno dimostrato. Oggi ce n'è esattamente una: la TSI Cup comincia due punti più dura del tuo livello, e infatti sulla sua riga seeded vedi un `+2` prima ancora di esserci entrato. Appena la corri una volta, comanda il tuo risultato e la correzione smette di applicarsi.

### Che cosa impara da una gara

Solo il tempo sul giro. Il riferimento è l'IA che si gioca il podio nella tua stessa classe, e il segnale è quanto dista il tuo giro migliore dal loro. Dove sei arrivato, quanti punti hai preso e quanto hai guadagnato non entrano nel conto.

Da una gara non impara assolutamente nulla quando succede una di queste cose:

- Non hai finito. Un ritiro non dice niente sul passo.
- Non hai fatto un giro valido.
- Meno di tre rivali della tua classe hanno segnato un giro. In una gara multiclasse conta solo la tua classe.
- Era una prova per un contratto, un **Superlicense Test** (il test di superlicenza) o la gara di calibrazione.
- **AI difficulty** era su **Inherited** in **Settings** → **Race setup**, quindi il mod non sa con che numero è girata la gara.
- Non sei su **Adaptive**. I preset e **Fixed** congelano ogni categoria dov'è.

Il registro annota quale dei casi era. Una categoria bloccata non è in questa lista: la gara conta lo stesso e il tuo giro viene comunque misurato, solo che il numero non si muove.

Nemmeno una gara da sola sposta una categoria. Ognuna decide sulle sue gare recenti e non sull'ultimo risultato, così un pomeriggio storto su una pista che non conosci resta in minoranza. L'eccezione è una gara persa in modo netto: quando il distacco è ampio la correzione passa subito, senza aspettare due weekend di conferma.

### Manual trim

**Manual trim** sta dentro la scheda **Adaptive** una volta che la scheda è selezionata: un meno e un più intorno a un numero con segno, da -5 a +5. Si somma a tutte le categorie ed è uno scostamento voluto, non una correzione — il mod sa che l'hai chiesto tu e non cerca di riassorbirlo.

Usalo quando la modalità ha azzeccato il numero ma tu vuoi correre sopra o sotto lo stesso.

### I lucchetti

**See more** → **Difficulty by category** ha un lucchetto su ogni riga e un interruttore **Lock all** in cima.

Una categoria bloccata smette di muoversi. Le sue gare continuano a contare per tutto il resto — soldi, XP, campionato, punteggio — e il lucchetto non congela il **Manual trim**, che continua ad applicarsi sopra. Il pannello lo dice in fondo: il lucchetto congela quello che la modalità impara; le tue gare contano lo stesso, la correzione manuale resta valida e la categoria pesa comunque sul tuo livello.

Una categoria seeded non si può bloccare da sola: il suo lucchetto è grigio e ne spiega il motivo, cioè che non ha un numero proprio da congelare, visto che sta ancora seguendo il tuo livello. **Lock all** invece la copre, e con **Lock all** attivo una categoria che provi per la prima volta parte dal tuo livello e lì resta.

## Dopo la gara

**Results** (la schermata dei risultati) ha due riquadri sulla difficoltà, e fanno cose diverse.

**How did it feel** ti chiede com'era il passo dell'IA in quella gara, su una scala di cinque gradini da **Way too easy** a **Way too hard**, con dei motivi facoltativi sotto: correvano compatti, erano sparpagliati e non c'era lotta, guidavano come robot, si sono fermati tutti allo stesso giro, non attaccano e non difendono mai, la partenza e il primo giro, il loro passo sul bagnato, era la mia macchina o la mia giornata e non loro. La risposta è il gradino che segni; il pulsante **Send** conferma soltanto una cosa già salvata.

L'effetto sulla tua partita è volutamente piccolo. Contano solo i due estremi, solo se dai la stessa risposta due volte di fila nella stessa categoria, e allora quella categoria si sposta di un punto. Tutto quello che sta in mezzo non cambia niente in locale, e una categoria che non hai ancora corso non ha un numero proprio da spostare, quindi lì la risposta viaggia e basta. Su un preset o su **Fixed** non muove proprio nulla, e la scheda ti dice dove finisce: o parte insieme alla gara quando esci da quella schermata, oppure — se la condivisione è spenta — resta sulla tua macchina e regola solo la tua partita.

**Unusual gap** è il riquadro oggettivo, e compare solo quando il distacco è troppo largo per essere credibile. Dice che hai girato una certa percentuale più veloce dell'IA che lottava per il podio, che è un divario troppo ampio da prendere per buono e che può dipendere dalla pista o dalla classe più che dal tuo livello; poi offre il livello che imposterebbe se a quella gara credesse — **Set it to 96** contro **It was a one off**, cioè un caso isolato. Funziona anche al contrario: se la più veloce era l'IA, il riquadro apre dicendo che l'IA in lotta per il podio ha girato quella percentuale più veloce di te.

Prima di chiudere la schermata, leggi la riga sotto. Quando dice che senza una risposta la gara non conterà per la difficoltà adattiva, vuol dire che il mod non ha applicato niente e sta aspettando te: rifiutare, ignorare o chiudere il gioco lasciano la categoria esattamente dov'era. È voluto, perché di solito un divario assurdo nasce da una macchina rotta o da una gomma andata, non da una difficoltà sbagliata, e un incidente non deve costarti diversi weekend puliti di risalita.

Per una categoria bloccata l'offerta non si arma mai.

## Aggressività ed errori

Sono impostazioni separate, e nessuna delle due è il numero della difficoltà.

**AI aggression**, sotto **Difficulty** in **Settings**, ha cinque pulsanti: **Auto**, **Low**, **Medium**, **High** e **Max**. **Auto** si ferma su **Medium** a ogni gradino della scala, e non è una svista.

Il motivo vale la pena conoscerlo prima di andare su **High**. Ogni rivale della tua griglia porta con sé la propria aggressività, presa dal suo profilo di pilota: qualcuno difende duro, qualcuno lascia passare. Il cursore globale di AMS2 non si somma a quei valori, li sovrascrive. Su **Max** tutti i piloti in griglia vengono inchiodati al massimo, su **High** vengono compressi in una fascia stretta vicino al vertice, e solo da **Medium** in giù ogni rivale conserva il carattere che gli è stato dato. Alza il cursore e ti ritrovi un plotone di attaccanti identici.

Quindi **Low** non spegne i contatti. Abbassa quanto attacca e difende il gruppo nel suo insieme; il rivale scritto aggressivo resta comunque la macchina più aggressiva in pista. E c'è una gara che ignora del tutto l'impostazione: un **Superlicense Test** gira sempre con aggressività al massimo, IA a 120 e gli errori dell'IA disattivati, perché deve essere difficile da vincere.

Gli errori non sono nelle tue mani finché **AI difficulty** è su **Auto**. Il mod scrive lui l'impostazione degli errori dell'IA di AMS2 per ogni gara: il massimo nelle serie fino al livello 4, un gradino più giù dal livello 5 in su. Nelle categorie giovanili i rivali bloccano le ruote, allargano e regalano posizioni più spesso che nell'élite, ed è parte di quello che fa sembrare il fondo della scala il fondo della scala. Se preferisci tenere il tuo valore, metti **AI difficulty** su **Inherited** in **Settings** → **Race setup** — ma così consegni l'intero blocco, difficoltà compresa, e da lì la categoria non impara più niente.

La pioggia è gestita a parte. Se una qualsiasi sessione del weekend è bagnata, l'impostazione dell'IA sul bagnato scende, e scende di più quanto più forte piove. Il numero dell'asciutto non viene toccato.

## Quanto vale la difficoltà

Il livello a cui corri non regala punti. Ogni rivale vale di più in termini di punteggio quando l'IA è alta, quindi la stessa vittoria paga una risalita maggiore, e anche la reputazione che frutta un arrivo a punti cresce con il livello dell'IA. Premi in denaro e XP invece non si muovono: quelli dipendono dalla serie, dal gruppo e da dove arrivi.

Il punteggio in questione è il numero in alto a destra nell'app, sotto il tuo nome, quello etichettato **REP** con quattro cifre. Quell'etichetta è nel posto sbagliato. **Quel numero è il tuo Rating, non i tuoi punti reputazione** — i punti reputazione sono la cifra piccola in **Market** (il mercato piloti), sotto **REPUTATION**. L'etichetta verrà corretta; fino ad allora, leggi l'angolo come il tuo Rating.

## Gare che non usano mai il tuo numero

| Gara | Con che IA gira |
|---|---|
| La gara di calibrazione | Il livello lasciato sul cursore nella schermata del manager |
| Una prova per un contratto | Fissa a 80, uguale per tutti |
| **Superlicense Test** | 120, aggressività massima, errori dell'IA spenti |
| Qualsiasi gara con **AI difficulty** su **Inherited** | Quello che avevi impostato nella tua Custom Race |

Nessuna delle quattro insegna niente alle tue categorie.

## Se qualcosa non torna

- **«La prima stagione è troppo facile, anche con l'IA a 120»** - controlla con che numero è partita davvero la gara, sul pannello di configurazione che il mod disegna sopra al gioco: c'è scritto **AI DIFFICULTY**. Se hai digitato 120 nei menu di AMS2, il mod l'ha sovrascritto al lancio, ed è esattamente il suo mestiere. Su un preset la cifra esce dal livello della serie, quindi una serie di livello 1 prende il fondo della fascia — 100 su **Extreme**, non 120. **Fixed** è la modalità che gira esattamente sul numero che scrivi, ovunque.
- **«Sale dopo la prima stagione?»** - no. Il cambio d'anno non lo tocca in alcun modo. Un preset sale man mano che corri serie di livello più alto, e **Adaptive** sale quando giri più veloce del riferimento da podio in una categoria.
- **«I rivali nel mio file Custom AI Drivers stanno a 0,3: è quella la difficoltà?»** - no. La cifra di ogni rivale lì è la sua quota del livello dell'IA, non un livello a sé: la testa del gruppo sta vicino al massimo dell'intervallo e la coda sotto, e quella distribuzione è ciò che fa sgranare un gruppo di esordienti e arrivare incollato un gruppo di professionisti. Alzare il livello dell'IA sposta tutto il gruppo verso l'alto; quelle cifre non cambiano.
- **«Il numero adattivo dell'app non è quello che ho visto in gioco»** - la cifra grande sulla scheda è il tuo livello, cioè la media fra le tue categorie, più la correzione. La gara gira sul numero della singola categoria più la stessa correzione. Apri **BY CATEGORY** con il puntatore e confronta la riga della categoria che hai corso.
- **«Perché non scende sotto 80?»** - se sei su **Medium**, 80 è il fondo della sua fascia per costruzione; **Easy** è il preset che gira fra 70 e 80. Su **Adaptive** può arrivare a 70, ma il numero grande è una media, quindi una sola categoria che scende lo muove appena: leggi le righe, non la media. E verifica che stia imparando: una categoria non impara nulla da una gara che hai ritirato, da una con meno di tre rivali della tua classe, mentre è bloccata o mentre **AI difficulty** è su **Inherited**.
- **«Ho scelto Easy quando ho creato il profilo e l'IA è identica»** - quello era il **Career pace**, il ritmo di carriera, non la difficoltà. Scala di un quarto in più o in meno i soldi, la REP e gli XP che guadagni, resta fisso per tutta la vita di quel salvataggio, e **Settings** lo mostra in sola lettura con la nota che non cambia l'IA in pista, perché quella si regola sul tuo passo. L'IA è il blocco **Difficulty** appena sopra.
- **«L'aggressività è su Low e mi tagliano lo stesso la strada»** - **Low** abbassa tutto il gruppo, non disinnesca i rivali aggressivi, che conservano il proprio carattere. Verifica anche che la gara non fosse un **Superlicense Test**, che gira sempre ad aggressività massima qualunque cosa tu abbia impostato.
- **«Ho messo gli errori dell'IA bassi nel gioco e me li ritrovo cambiati»** - il mod scrive quell'impostazione a ogni gara finché **AI difficulty** è su **Auto**: il massimo fino al livello 4, un gradino sotto più in alto. **Inherited** te la restituisce, insieme alla difficoltà.
- **«Una categoria mostra un numero che non ho mai raggiunto»** - cerca **SEEDED** e la dicitura «dalla comunità · mai corsa» sulla riga. Sta seguendo il tuo livello, più una correzione se quella categoria ne ha una. La tua prima gara lì sostituisce entrambe le cose.
- **«Dopo una gara la difficoltà della categoria non si è mossa»** - apri **Settings** → **Support** → **View log** e leggi i file nella cartella che si apre. Una gara scartata registra il motivo dello scarto, e una gara che ha insegnato qualcosa registra il numero prima e il numero dopo.
- **«Ho risposto Way too easy e non è successo niente»** - serve la stessa risposta estrema due volte di fila nella stessa categoria. Non fa nulla fuori da **Adaptive**, nulla in una categoria che non hai ancora corso e nulla in una bloccata.
- **«Mi è uscito il riquadro Unusual gap, l'ho ignorato e la difficoltà è rimasta ferma»** - è l'esito previsto. Quando il riquadro avverte che la gara non conterà senza una risposta, non è stato applicato niente, e l'unico pulsante che cambia qualcosa è **Set it to**.
- **«Ho bloccato una categoria e il mio livello è cambiato lo stesso»** - il lucchetto congela il numero di quella categoria. La categoria continua a pesare sulla media, la correzione manuale si applica comunque sopra e le altre categorie continuano a imparare.

## Vedi anche

- [Settings](IT-Settings)
- [La gara di calibrazione](IT-The-Calibration-Race)
- [Rivali e griglie](IT-Rivals-And-Grids)
- [Leggere i tuoi risultati](IT-Reading-Your-Results)
- [Superlicenze](IT-Superlicenses)
- [I provini](IT-Tryouts)
- [Creare il tuo pilota](IT-Creating-Your-Driver)
- [Meteo e formato di gara](IT-Weather-And-Race-Format)
- [Glossario](IT-Glossary)
- [Risoluzione dei problemi](IT-Troubleshooting)

---

[English](Difficulty-And-Adaptive-AI) · [Español](ES-Difficulty-And-Adaptive-AI) · [Português](PT-Difficulty-And-Adaptive-AI) · **Italiano** · [Deutsch](DE-Difficulty-And-Adaptive-AI) · [Français](FR-Difficulty-And-Adaptive-AI) · [Русский](RU-Difficulty-And-Adaptive-AI) · [한국어](KO-Difficulty-And-Adaptive-AI)

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
