# Difficoltà e IA adattiva

Il livello di IA con cui parte ogni gara: da dove esce quel numero, che cosa lo muove da solo e come riprenderne il comando.

## Un numero solo, fra 70 e 120

Tutta questa pagina parla di una cifra sola: la forza dell'IA che il mod scrive nella tua gara. Va da 70 a 120 — è la scala del cursore di calibrazione, ed è quella su cui è disegnata ogni riga di **Difficoltà per categoria**, il pannello della difficoltà categoria per categoria. Fuori da quell'intervallo il mod non scrive mai nulla.

Si decide in **Impostazioni** → **Difficoltà**. Il sottotitolo del blocco annuncia che serve a fissare il livello di sfida complessivo, e dentro ci sono sei schede: **Facile**, **Media**, **Difficile**, **Estrema**, **Adattiva** e **Fissa**.

Il numero con cui una gara è davvero partita puoi sempre verificarlo, senza fidarti di una riga di questa pagina. Mentre il mod prepara la gara, il pannello che disegna sopra al gioco riporta **DIFFICOLTÀ IA** con la cifra, e subito dopo il valore di aggressività come `agr`. E in **Impostazioni** → **Supporto** → **Registro attività** → **Vedi registro** si apre la cartella dove finiscono i registri: ogni cambio di difficoltà è annotato lì, con la categoria, il numero prima e il numero dopo.

## Le sei modalità

| Scheda | Chi fissa il numero | Dove finisce |
|---|---|---|
| **Facile** | Il livello della serie in cui entri | fra 70 e 80 |
| **Media** | Il livello della serie in cui entri | fra 80 e 90 |
| **Difficile** | Il livello della serie in cui entri | fra 90 e 100 |
| **Estrema** | Il livello della serie in cui entri | fra 100 e 120 |
| **Adattiva** | Il tuo passo, tenuto per categoria | fra 70 e 120 |
| **Fissa** | Tu | fra 70 e 120 |

I quattro preset sono una rampa dentro la propria fascia. Una serie di livello 1 prende il fondo della fascia, una di livello 7 la cima, e i livelli intermedi si distribuiscono in modo regolare. Il livello che conta è quello della serie, non il tuo: è il **TIER N** stampato su una serie in **Paddock** (la schermata dei team e dei sedili), e sono i livelli da **L1** a **L7** di **Albero**. L'anno di calendario non c'entra nulla, quindi un preset non diventa più duro perché è finita una stagione. Diventa più duro quando corri più in alto nella scala.

Questo spiega anche il pavimento contro cui sbatte tanta gente. **Media** parte da 80 e sotto non scende, perché 80 è il fondo della sua fascia. Il preset che va sotto 80 è **Facile**. **Adattiva** e **Fissa** arrivano entrambe a 70.

**Fissa** è quella che ignora tutto il resto. Selezionala e la scheda apre un cursore, che parte da 90: il valore su cui lo lasci è quello con cui gira ogni gara, lo stesso numero in un monomarca per esordienti e in un prototipo ufficiale, qualunque risultato tu faccia.

Una cosa le schede la promettono più del dovuto. Le descrizioni dei preset parlano di aiuti, danni e penalità — IA morbida, tutti gli aiuti, nessun danno; IA al massimo, nessun aiuto, danni pieni e penalità severe. La modalità scrive solo il numero dell'IA. Aiuti, danni e penalità restano esattamente dove li hai messi nelle opzioni di AMS2, in tutte le modalità.

## La difficoltà adattiva

**Adattiva** è la modalità su cui resta un profilo nuovo dopo la gara di calibrazione, ed è l'unica che impara.

### Non è un numero, è uno per categoria

La cifra grande sulla scheda **Adattiva** è il tuo livello: la media delle categorie che hai davvero corso, una categoria un voto, più il tuo **Aggiustamento manuale**, la correzione manuale. La scheda lo dice apertamente: il tuo livello è la media fra le tue categorie.

Il numero con cui gira una gara è invece quello di quella categoria, più la stessa correzione. Le due cifre quindi non coincidono quasi mai, ed è il motivo abituale per cui app e gioco sembrano non andare d'accordo.

Passa il puntatore sopra al numero grande e si apre **PER CATEGORIA**, una riga per categoria: il suo numero, quanto dista dal tuo livello e su quante gare si regge. **Vedi di più** apre **Difficoltà per categoria**, il pannello completo, con ogni categoria disegnata sulla stessa scala da 70 a 120 e una tacca a segnare il tuo livello, così vedi al volo quali stanno in alto e quali in basso.

Una categoria che non hai mai corso non ha un numero suo. Prende in prestito il tuo livello. Nella tendina **PER CATEGORIA** la sua riga riporta «dalla comunità · mai corsa» al posto del conteggio delle gare; in **Difficoltà per categoria** è marcata **STIMATA** e la cifra porta una `≈`. Corrila una volta e comincia a tenersi la sua.

Una categoria che corri per la prima volta parte dal tuo numero abituale più la maggior parte di quello che è servito agli altri giocatori nelle loro prime gare lì, misurato dai dati di gara condivisi. TSI Cup e karting partono 8 punti più in alto, Copa Uno 1 più in alto, e le TC60S 3 o 4 più in basso. La tua prima stagione punta a farti correre secondo o terzo, abbastanza vicino da vincere qualche gara, e nelle prime tre gare di ogni categoria si regola più in fretta, fino a 16 punti per gara in entrambe le direzioni. Dalla quarta gara in poi, e dalla seconda stagione, si muove al massimo di 8 punti per gara, e una gara anomala cambia il numero solo se accetti l'offerta.

### Che cosa impara da una gara

Solo il tempo sul giro. Il riferimento è l'IA che si gioca il podio nella tua stessa classe, e il segnale è quanto dista il tuo giro migliore dal loro. Dove sei arrivato, quanti punti hai preso e quanto hai guadagnato non entrano nel conto.

Da una gara non impara assolutamente nulla quando succede una di queste cose:

- Non hai finito. Un ritiro non dice niente sul passo.
- Non hai fatto un giro valido.
- Meno di tre rivali della tua classe hanno segnato un giro. In una gara multiclasse conta solo la tua classe.
- Era una prova per un contratto, un **TEST DI SUPERLICENZA** o la gara di calibrazione.

- **Difficoltà IA** era su **Ereditato** in **Impostazioni** → **Setup gara**, quindi il mod non sa con che numero è girata la gara.
- Non sei su **Adattiva**. I preset e **Fissa** congelano ogni categoria dov'è.

Una gara sul bagnato muove il numero come una sull'asciutto, e il numero scende con la stessa rapidità con cui sale.

Il registro annota quale dei casi era. Una categoria bloccata non è in questa lista: la gara conta lo stesso e il tuo giro viene comunque misurato, solo che il numero non si muove.

Nemmeno una gara da sola sposta una categoria. Ognuna decide sulle sue gare recenti e non sull'ultimo risultato, così un pomeriggio storto su una pista che non conosci resta in minoranza. L'eccezione è una gara persa in modo netto: quando il distacco è ampio la correzione passa subito, senza aspettare due weekend di conferma.

### Manual trim

**Aggiustamento manuale** sta dentro la scheda **Adattiva** una volta che la scheda è selezionata: un meno e un più intorno a un numero con segno, da -10 a +10. Si somma a tutte le categorie ed è uno scostamento voluto, non una correzione — il mod sa che l'hai chiesto tu e non cerca di riassorbirlo.

Usalo quando la modalità ha azzeccato il numero ma tu vuoi correre sopra o sotto lo stesso.

### I lucchetti

**Vedi di più** → **Difficoltà per categoria** ha un lucchetto su ogni riga e un interruttore **Blocca tutte** in cima.

Una categoria bloccata smette di muoversi. Le sue gare continuano a contare per tutto il resto — soldi, XP, campionato, punteggio — e il lucchetto non congela il **Aggiustamento manuale**, che continua ad applicarsi sopra. Il pannello lo dice in fondo: il lucchetto congela quello che la modalità impara; le tue gare contano lo stesso, la correzione manuale resta valida e la categoria pesa comunque sul tuo livello.

Una categoria seeded non si può bloccare da sola: il suo lucchetto è grigio e ne spiega il motivo, cioè che non ha un numero proprio da congelare, visto che sta ancora seguendo il tuo livello. **Blocca tutte** invece la copre, e con **Blocca tutte** attivo una categoria che provi per la prima volta parte dal tuo livello e lì resta.

## Dopo la gara

**Risultati** ha due riquadri sulla difficoltà, e fanno cose diverse.

**Come ti è sembrata** ti chiede com'era il passo dell'IA in quella gara, su una scala di cinque gradini da **Troppo facile** a **Troppo difficile**, con dei motivi facoltativi sotto: correvano compatti, erano sparpagliati e non c'era lotta, guidavano come robot, si sono fermati tutti allo stesso giro, non attaccano e non difendono mai, la partenza e il primo giro, il loro passo sul bagnato, era la mia macchina o la mia giornata e non loro. La risposta è il gradino che segni; il pulsante **Invia** conferma soltanto una cosa già salvata.

L'effetto sulla tua partita è volutamente piccolo. Contano solo i due estremi, solo se dai la stessa risposta due volte di fila nella stessa categoria, e allora quella categoria si sposta di un punto. Tutto quello che sta in mezzo non cambia niente in locale, e una categoria che non hai ancora corso non ha un numero proprio da spostare, quindi lì la risposta viaggia e basta. Su un preset o su **Fissa** non muove proprio nulla, e la scheda ti dice dove finisce: o parte insieme alla gara quando esci da quella schermata, oppure — se la condivisione è spenta — resta sulla tua macchina e regola solo la tua partita.

**Distacco insolito** è il riquadro oggettivo, e compare solo quando il distacco è troppo largo per essere credibile. Dice che hai girato una certa percentuale più veloce dell'IA che lottava per il podio, che è un divario troppo ampio da prendere per buono e che può dipendere dalla pista o dalla classe più che dal tuo livello; poi offre il livello che imposterebbe se a quella gara credesse — **Set it to 96** contro **È stato un caso isolato**. Funziona anche al contrario: se la più veloce era l'IA, il riquadro apre dicendo che l'IA in lotta per il podio ha girato quella percentuale più veloce di te.

Prima di chiudere la schermata, leggi la riga sotto. Quando dice che senza una risposta la gara non conterà per la difficoltà adattiva, vuol dire che il mod non ha applicato niente e sta aspettando te: rifiutare, ignorare o chiudere il gioco lasciano la categoria esattamente dov'era. È voluto, perché di solito un divario assurdo nasce da una macchina rotta o da una gomma andata, non da una difficoltà sbagliata, e un incidente non deve costarti diversi weekend puliti di risalita.

Per una categoria bloccata l'offerta non si arma mai.

## Aggressività ed errori

Sono impostazioni separate, e nessuna delle due è il numero della difficoltà.

**Aggressività IA**, sotto **Difficoltà** in **Impostazioni**, ha cinque pulsanti: **Auto**, **Bassa**, **Media**, **Alta** e **Massima**. **Auto** si ferma su **Media** a ogni gradino della scala, e non è una svista.

Il motivo vale la pena conoscerlo prima di andare su **Alta**. Ogni rivale della tua griglia porta con sé la propria aggressività, presa dal suo profilo di pilota: qualcuno difende duro, qualcuno lascia passare. Il cursore globale di AMS2 non si somma a quei valori, li sovrascrive. Su **Massima** tutti i piloti in griglia vengono inchiodati al massimo, su **Alta** vengono compressi in una fascia stretta vicino al vertice, e solo da **Media** in giù ogni rivale conserva il carattere che gli è stato dato. Alza il cursore e ti ritrovi un plotone di attaccanti identici.

Quindi **Bassa** non spegne i contatti. Abbassa quanto attacca e difende il gruppo nel suo insieme; il rivale scritto aggressivo resta comunque la macchina più aggressiva in pista. E c'è una gara che ignora del tutto l'impostazione: un **TEST DI SUPERLICENZA** gira sempre con aggressività al massimo, IA a 120 e gli errori dell'IA disattivati, perché deve essere difficile da vincere.

Gli errori non sono nelle tue mani finché **Difficoltà IA** è su **Auto**. Il mod scrive lui l'impostazione degli errori dell'IA di AMS2 per ogni gara: il massimo nelle serie fino al livello 4, un gradino più giù dal livello 5 in su. Gli eventi speciali fanno eccezione: ogni evento imposta il suo, e uno che non lo dice usa l'impostazione **x2** del gioco. Nelle categorie giovanili i rivali bloccano le ruote, allargano e regalano posizioni più spesso che nell'élite, ed è parte di quello che fa sembrare il fondo della scala il fondo della scala. Se preferisci tenere il tuo valore, metti **Difficoltà IA** su **Ereditato** in **Impostazioni** → **Setup gara** — ma così consegni l'intero blocco, difficoltà compresa, e da lì la categoria non impara più niente.

C'è un solo numero per categoria, pioggia inclusa. Sotto la pioggia corri con il numero della tua categoria, e la differenza tra i piloti viene dall'abilità sul bagnato di ciascuno; con pioggia forte, TSI Cup e karting tengono conto di quanto diversamente guida lì l'IA.

## Quanto vale la difficoltà

Il livello a cui corri non regala punti. Ogni rivale vale di più in termini di punteggio quando l'IA è alta, quindi la stessa vittoria paga una risalita maggiore, e anche la reputazione che frutta un arrivo a punti cresce con il livello dell'IA. Premi in denaro e XP invece non si muovono: quelli dipendono dalla serie, dal gruppo e da dove arrivi.

Il punteggio in questione è il numero in alto a destra nell'app, sotto il tuo nome, etichettato **RATING**. I punti reputazione sono una cifra a parte, sulla scheda **REP** di **Risultati**.

## Gare che non usano mai il tuo numero

| Gara | Con che IA gira |
|---|---|
| La gara di calibrazione | Il livello lasciato sul cursore nella schermata del manager |
| Un tryout | Il numero che avrebbe una gara in quella serie, dalla tua modalità di difficoltà e dal livello della classe |
| **TEST DI SUPERLICENZA** | 120, aggressività massima, errori dell'IA spenti |
| Qualsiasi gara con **Difficoltà IA** su **Ereditato** | Quello che avevi impostato nella tua Custom Race |

Nessuna delle quattro insegna qualcosa alle tue categorie. In difficoltà adattiva i tryout sono un po' più duri dalla 0.8.3: battere quattro rivali richiede più o meno il passo di chi lotta davanti in una griglia piena. Con una difficoltà fissa il tuo numero viene rispettato.

## Se qualcosa non torna

- **«La prima stagione è troppo facile, anche con l'IA a 120»** - controlla con che numero è partita davvero la gara, sul pannello di configurazione che il mod disegna sopra al gioco: c'è scritto **DIFFICOLTÀ IA**. Se hai digitato 120 nei menu di AMS2, il mod l'ha sovrascritto al lancio, ed è esattamente il suo mestiere. Su un preset la cifra esce dal livello della serie, quindi una serie di livello 1 prende il fondo della fascia — 100 su **Estrema**, non 120. **Fissa** è la modalità che gira esattamente sul numero che scrivi, ovunque.
- **«Sale dopo la prima stagione?»** - no. Il cambio d'anno non lo tocca in alcun modo. Un preset sale man mano che corri serie di livello più alto, e **Adattiva** sale quando giri più veloce del riferimento da podio in una categoria.
- **«I rivali nel mio file Custom AI Drivers stanno a 0,3: è quella la difficoltà?»** - no. La cifra di ogni rivale lì è la sua quota del livello dell'IA, non un livello a sé: la testa del gruppo sta vicino al massimo dell'intervallo e la coda sotto, e quella distribuzione è ciò che fa sgranare un gruppo di esordienti e arrivare incollato un gruppo di professionisti. Alzare il livello dell'IA sposta tutto il gruppo verso l'alto; quelle cifre non cambiano.
- **«Il numero adattivo dell'app non è quello che ho visto in gioco»** - la cifra grande sulla scheda è il tuo livello, cioè la media fra le tue categorie, più la correzione. La gara gira sul numero della singola categoria più la stessa correzione. Apri **PER CATEGORIA** con il puntatore e confronta la riga della categoria che hai corso.
- **«Perché non scende sotto 80?»** - se sei su **Media**, 80 è il fondo della sua fascia per costruzione; **Facile** è il preset che gira fra 70 e 80. Su **Adattiva** può arrivare a 70, ma il numero grande è una media, quindi una sola categoria che scende lo muove appena: leggi le righe, non la media. E verifica che stia imparando: una categoria non impara nulla da una gara che hai ritirato, da una con meno di tre rivali della tua classe, mentre è bloccata o mentre **Difficoltà IA** è su **Ereditato**.
- **«Ho scelto Easy quando ho creato il profilo e l'IA è identica»** - quello era il **Ritmo di carriera**, non la difficoltà. Scala di un quarto in più o in meno i soldi, la REP e gli XP che guadagni, e non cambia l'IA in pista. Lo puoi cambiare in **Impostazioni**; l'IA la regola il blocco **Difficoltà**.
- **«L'aggressività è su Low e mi tagliano lo stesso la strada»** - **Bassa** abbassa tutto il gruppo, non disinnesca i rivali aggressivi, che conservano il proprio carattere. Verifica anche che la gara non fosse un **TEST DI SUPERLICENZA**, che gira sempre ad aggressività massima qualunque cosa tu abbia impostato.
- **«Ho messo gli errori dell'IA bassi nel gioco e me li ritrovo cambiati»** - il mod scrive quell'impostazione a ogni gara finché **Difficoltà IA** è su **Auto**: il massimo fino al livello 4, un gradino sotto più in alto. **Ereditato** te la restituisce, insieme alla difficoltà.
- **«Una categoria mostra un numero che non ho mai raggiunto»** - cerca **STIMATA** e la dicitura «dalla comunità · mai corsa» sulla riga. Sta seguendo il tuo livello, più una correzione se quella categoria ne ha una. La tua prima gara lì sostituisce entrambe le cose.
- **«Dopo una gara la difficoltà della categoria non si è mossa»** - apri **Impostazioni** → **Supporto** → **Vedi registro** e leggi i file nella cartella che si apre. Una gara scartata registra il motivo dello scarto, e una gara che ha insegnato qualcosa registra il numero prima e il numero dopo.
- **«Ho risposto Way too easy e non è successo niente»** - serve la stessa risposta estrema due volte di fila nella stessa categoria. Non fa nulla fuori da **Adattiva**, nulla in una categoria che non hai ancora corso e nulla in una bloccata.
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

_Zero to Apex 0.8.3 - page reviewed 2026-12-22._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
