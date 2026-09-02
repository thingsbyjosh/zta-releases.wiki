# Rivali e griglie

Chi si schiera con te, quanti sono, quanto vanno forte e come corrono.

> L'app non è tradotta in italiano: nomi di schermate, schede e pulsanti restano quelli che vedi a video, in inglese. Qui li trovi in grassetto, spiegati la prima volta che compaiono.

## La griglia è scritta prima che il gioco parta

Ogni classe che la carriera fa correre ha il suo gruppo di piloti con nome e cognome. L'app scrive quei gruppi dentro `UserData\CustomAIDrivers`, nella cartella di Automobilista 2, ogni volta che premi **Play**, un istante prima che si apra Steam.

Automobilista 2 legge quella cartella una volta sola, mentre carica, e non ci torna più. Da questo fatto discende quasi tutto il resto della pagina. Una firma, un ritiro, un nuovo limite di vetture o il passaggio a un altro profilo di carriera arrivano in pista al lancio successivo, non alla gara successiva.

Quando l'app si accorge che gli schieramenti in pista sono rimasti indietro, te lo dice nella barra in alto: **The grids on track are out of date** — i piloti hanno cambiato sedile da quando AMS2 è partito, il gioco legge le griglie solo all'avvio, quindi riavvialo per correre contro gli schieramenti nuovi — con un pulsante **Restart AMS2 now**. Non te lo propone mai durante una gara che hai già lanciato.

## Chi c'è là fuori

Sulla tua griglia convivono tre tipi di pilota.

**Il gruppo reale della serie.** Le persone che quel campionato l'hanno corso davvero, con il loro nome e la loro bandiera. Nelle stagioni che arrivano con uno schieramento fissato — storiche e moderne allo stesso modo — ogni pilota si tiene anche il proprio numero di gara e la propria livrea per tutto l'anno, così la macchina accanto a te non cambia colore da un round all'altro. Quegli schieramenti sono ordinati come è finita la stagione vera, quindi se una griglia va accorciata i primi a restare fuori sono quelli arrivati più in basso quell'anno. I nomi dei team sono quelli che Automobilista 2 usa per quelle vetture, non i marchi reali.

**La generazione che cresce con te.** Un gruppo di piloti inventati comincia nel karting il tuo stesso anno e sale fin dove arriva il proprio tetto. Qualcuno arriva in cima insieme a te; altri si arenano nelle categorie minori e spariscono. Quattro ti seguono di serie in serie e ti scrivono in **Inbox** (la casella della posta): Lucia Vega, Kenji Mori, Thiago Rocha e Amara Diallo. Lucia corre solo serie moderne, quindi una stagione d'epoca non te la metterà davanti. Il loro talento è innato e non cresce con gli anni: quello che cresce è la loro notorietà. Invecchiano e si ritirano insieme a te.

**I piloti che il mondo inventa.** I sedili lasciati liberi da ritiri e promozioni vengono riempiti dal basso con esordienti fra i diciassette e i ventidue anni. I loro nomi sono ricombinati da nomi e cognomi reali della stessa nazionalità di chi già corre in quella serie, così una serie brasiliana produce esordienti brasiliani e non un nome pescato a caso.

Tutto il gruppo lo puoi leggere senza lanciare niente. **Paddock** (la mappa dei team) mostra chi guida dove e fino a quando, e quali sedili sono liberi. **Times** (il registro dei tempi) conserva griglia completa e tempi sul giro di ogni gara che hai corso. **Championships** ha la classifica. **Profile** ti mostra i rivali più vicini con il confronto diretto, e la classifica mondiale.

## Nomi, bandiere e numeri

Ogni pilota entra nel gioco con un nome e un codice di nazione. Automobilista 2 butta via senza dire nulla un codice che non riconosce, e da lì in poi quel pilota corre sotto la bandiera sbagliata. Perciò ogni nazione viene verificata prima che una griglia venga scritta, e le grafie alternative più comuni di un paese vengono tradotte nel codice che il gioco capisce davvero.

Il punteggio accanto al nome di un rivale in **Profile** e nella classifica mondiale è sulla stessa scala del tuo. Un'etichetta da tenere a mente mentre lo leggi: l'angolo in alto a destra mostra **REP** seguito da un numero di quattro cifre, e quel numero è il tuo Rating, non i tuoi punti reputazione. L'etichetta è nel posto sbagliato e verrà corretta. I punti reputazione sono la cifra piccola in **Market**, sotto **REPUTATION** — vedi [Glossario](IT-Glossary).

Se l'app ti mostra un codice dove dovrebbe esserci un nome, è un pilota che il mondo ha inventato per coprire un sedile vuoto e a cui la costruzione del nome è fallita. Esistono solo dalla tua seconda stagione in poi, quando cominciano i ritiri, ed è per questo che nessuno lo vede al primo anno. Vale la pena segnalarlo: vedi [Segnalare un problema](IT-Reporting-A-Bug).

## Quante vetture

Ogni classe schiera il numero di vetture del campionato che rappresenta, e a deciderlo è un numero solo: i posti che la gara chiede e i piloti scritti nel file della griglia sono sempre lo stesso conteggio. La cosa pesa più di quanto sembri. Se i nomi sono troppo pochi, il gioco riempie il resto della griglia con la sua IA generica. Se sono troppi, sceglie lui quali dei nostri corrono, e lo fa in modo diverso a ogni round, così il campionato non sarebbe corso dalle stesse persone per tutta la stagione.

Due cose tagliano quel numero. Una classe non può schierare più vetture delle livree che ha — non puoi mettere in griglia una macchina che nessuno ha dipinto — e non può schierare più persone di quante ce ne siano disponibili a guidarle, quindi una classe con un campionato enorme può comunque correre con un gruppo ridotto.

La risposta ce l'hai prima di scendere in pista: nella schermata pre-gara c'è **Grid** con il numero, sulla stessa riga del nome della pista. E lo porta anche ogni scheda di gara in **Race** (il calendario).

**Settings** → **Performance** → **Most cars on track** invece è tua, ed è un'impostazione che riguarda il tuo PC più che la corsa: **No limit**, 32, 24, 20 o 16. Le griglie più grandi vengono tagliate a quel numero, quelle più piccole restano come sono, e un weekend multiclasse divide il limite fra le sue classi. Ha effetto dal lancio successivo: dopo che la cambi la nota diventa ambra e te lo dice, e ti invita a riavviare il gioco se in quel momento è aperto.

Un weekend multiclasse conta come un unico evento, non come più campionati sovrapposti: il totale è dell'evento, diviso in parti uguali fra le classi presenti, e la classe che riesce a schierare meno vetture fa da tetto alla quota di tutti. Con pochi posti per classe in un evento a quattro classi, non tutti i titolari corrono ogni gara. Le gare di durata sono così.

Un posto in griglia è tuo. Quando firmi per un team prendi una delle sue vetture, e il pilota che l'aveva smette di correrla: la tua livrea viene scambiata con una libera, il che tiene pieno il gruppo. Se non ce n'è nessuna libera resta com'era, perché uno slot vuoto viene riempito da una vettura dell'IA generica e quello è peggio.

## Quanto vanno forte

A decidere la forma di un gruppo sono due cose separate. La classe decide quanto è largo; i piloti decidono l'ordine al suo interno.

Ogni classe ha il suo ventaglio, cioè di quanto l'ultima vettura gira più lenta della prima. Una scuola monomarca per principianti arriva sgranata; un gruppo professionistico arriva incollato. La griglia viene distribuita dentro quella finestra per posizione: l'asso in cima, il centro gruppo sul punto medio reale della classe, l'ultimo sul fondo della classe. Lo stato del tuo mondo decide chi sta dove, mai quanto diventa lenta la griglia, così un gruppo per principianti offre la stessa lotta al quinto anno di salvataggio come il primo giorno.

Conta anche la macchina, e la macchina è del team, non del pilota. Le due vetture di un team hanno esattamente lo stesso materiale, quindi non esiste il compagno di squadra che si prende quella buona, e un pilota medio con materiale forte finisce davanti a uno migliore con materiale scarso. In un monomarca — Carrera Cup, le Caterham, ARC Camaro — quella differenza è zero per definizione: le vetture sono identiche e a separarle c'è solo il pilota. In un'epoca di costruttori liberi il divario è enorme e macchine buone e pessime condividono la stessa griglia. L'affidabilità corre sullo stesso asse, quindi la frequenza dei ritiri che vedi dipende da che cosa guida il gruppo.

Sopra a tutto questo c'è il numero della difficoltà, ed è quello che muove ogni cosa insieme: alzalo e tutto il gruppo diventa più veloce e più compatto, abbassalo e la stessa griglia si sgrana. Quel numero vive in **Settings** → **Difficulty** — vedi [Difficoltà e IA adattiva](IT-Difficulty-And-Adaptive-AI).

## Come corrono

I rivali non sono un solo pilota fotocopiato lungo la griglia. Ognuno porta la propria aggressività, la difesa, la costanza, la frequenza degli errori, le partenze, il passo sul bagnato, la cura delle gomme, il bersaglio di consumo e il giro in cui monta le gomme da pioggia. Sono le ultime due voci a impedire che tutto il gruppo si fermi allo stesso giro e passi alle rain nello stesso momento.

**Settings** → **AI aggression** — quanto forte i rivali attaccano e difendono — offre **Auto**, **Low**, **Medium**, **High** e **Max**, e la sua nota spiega che **Auto** si adatta alla fase della tua carriera (più sali, più dura diventa la corsa), che un valore fisso si applica a ogni gara e che i test di accesso girano sempre al massimo.

Vale la pena capire che cosa faccia davvero quel comando, perché coglie molti di sorpresa. È l'aggressività globale del gioco, e il gioco la usa per rimappare l'aggressività che ogni pilota si porta dietro, non per spegnere l'attacco. Sopra **Medium** la rimappatura appiattisce tutti: su **Max** ogni rivale diventa aggressivo allo stesso modo e il carattere scritto nella griglia smette di esistere. **Medium** è l'unica posizione che conserva l'intero ventaglio, ed è il motivo per cui **Auto** non va mai oltre.

Sotto a tutto questo, nessun rivale viene scritto con aggressività zero, e non per caso. Un gruppo che non attacca mai è una processione, e un attacco timido abbinato a una difesa cocciuta è esattamente la combinazione che rende una gara impossibile da sorpassare. Quindi **Low** ti compra una griglia più calma, non una passiva, e qualcuno all'interno te lo ritroverai comunque.

Anche gli affondi nascono dagli errori, che sono una manopola a parte e che l'app regola per te: al massimo nelle categorie basse, un gradino sotto ai livelli d'élite. È voluto — un rivale che non blocca mai una ruota non sta correndo. Quello che imposti nei menu di Automobilista 2 non sopravvive, perché la gara viene ricostruita al lancio. Se preferisci tenere i tuoi numeri, porta la riga **AI difficulty** di **Settings** → **Race setup** → **Auto or Inherited** su **Inherited**: con **Auto** abilità, aggressività ed errori arrivano dalle tue impostazioni di **Difficulty**; con **Inherited** vale la forza dell'IA che hai impostato nel gioco. I test di accesso forzano comunque l'IA al massimo.

Le bandiere blu seguono la vettura. Le monoposto lasciano strada prima di quanto facciano le vetture chiuse a chi sta per doppiarle. In un weekend multiclasse la classe più lenta non cede affatto: tiene la sua traiettoria. Con la classe veloce che arriva di continuo, una classe più lenta che si scansa ogni volta finisce da sola nella ghiaia.

## Benzina, gomme e soste per l'IA

L'IA vive sotto gli stessi moltiplicatori di consumo e usura che hai tu. **Settings** → **Race setup** contiene **Auto race multipliers**, che scala usura gomme e consumo alla lunghezza reale di ogni gara. Alza **Tyre wear** e **Fuel usage** nelle gare corte perché la strategia continui a contare, e a fine gara rimette a posto la tua impostazione globale.

Il rifornimento è vietato solo dove lo vietava il regolamento vero. Il motivo è brutale: vietare il rifornimento è una regola rigida che vincola anche l'IA, e un rivale che resta a secco si ferma in pista e basta. Altrove è consentito, il che non obbliga nessuno a fermarsi — in uno sprint senza sosta obbligatoria in pit lane non entra comunque nessuno. Se ci sia una sosta obbligatoria, quante gomme vadano cambiate e quale sia il limite in corsia dei box dipendono dalla serie e dal formato del round: un round di durata aggiunge sempre la sosta e consente il rifornimento, uno sprint toglie la sosta obbligatoria. La schermata pre-gara elenca che cosa vale prima che tu scenda in pista — vedi [Meteo e formato di gara](IT-Weather-And-Race-Format).

## I tuoi file Custom AI

Se avevi già dei file in `UserData\CustomAIDrivers`, l'app non li distrugge. La prima volta che tocca uno slot mette da parte il tuo file e lo conserva; da lì in poi sovrascrive solo i propri. Uno slot che era vuoto viene marcato come nostro, così un file scritto da noi non può mai spacciarsi per il tuo originale. Se la copia di sicurezza non riesce, per quella classe non viene scritto nulla: una classe senza la nostra griglia è meglio di te senza il tuo file.

**Restore originals** annulla tutto. Sta nel piè di pagina della schermata **Play**, accanto all'interruttore **Low RAM (experimental)**. Passaci sopra e il suggerimento spiega esattamente che cosa fa: il mod carriera scrive le proprie griglie IA in UserData\CustomAIDrivers, salvando i file che avevi già; questo ripristina i tuoi originali e rimuove i file del mod. Chiudi prima AMS2; il mod riscriverà le griglie alla prossima partita.

Servono due pressioni: il pulsante, poi **Confirm restore**. Automobilista 2 deve essere chiuso. Con il gioco aperto ti dice di chiuderlo prima, perché i suoi file sono in uso mentre gira, e non tocca niente; e se l'app non riesce a stabilire se il gioco è in esecuzione, si rifiuta allo stesso modo invece di tirare a indovinare. Quando va a buon fine riporta quanti dei tuoi file sono tornati e quanti dei nostri sono stati rimossi.

Due cose sorprendono. Il ripristino dura fino al lancio successivo: premere **Play** riscrive le griglie, perché preparare la tua gara vuol dire questo. E tocca solo gli slot che portano il nostro marchio: un file in quella cartella che non abbiamo scritto noi non viene mai cancellato. Per liberarsi delle griglie in modo definitivo bisogna disinstallare: vedi [Aggiornare e disinstallare](IT-Updating-And-Uninstalling).

Un pacchetto di livree che porta con sé anche piloti IA viene trattato allo stesso modo. Installalo da **Skins** ed entrano solo le skin: il pacchetto include anche piloti IA, ma vengono installate solo le skin, perché i piloti li gestisce la tua carriera.

## Quando il gioco butta via la griglia senza dirlo

Automobilista 2 lega ogni pilota a una vettura tramite il nome della livrea. Se quel nome non corrisponde a una livrea davvero installata, il gioco scarta l'intera voce di quella vettura e ci mette uno dei suoi piloti, con abilità predefinite. Non c'è nessun errore e nessun avviso: la gara parte, e l'unica cosa che noti è che l'IA si comporta in modo strano.

Le cause sono due e vogliono rimedi diversi.

| Che cosa è successo | Che cosa fare |
|---|---|
| Un pacchetto di livree ha rinominato le livree a cui punta la griglia | Rimuovi o disattiva il pacchetto, poi lancia di nuovo dall'app e riavvia Automobilista 2 |
| La pista usa un kit aerodinamico diverso, quindi la classe ha un altro nome | La griglia è scritta per tutte le varianti aerodinamiche che conosciamo; se succede ancora, segnala il nome della classe perché la variante venga aggiunta |

La seconda è il motivo per cui circuiti a basso carico come Monza e Le Mans, e gli ovali, un tempo correvano con un gruppo generico: la vettura cambia carrozzeria, il gioco cerca la griglia sotto quell'altro nome e non trovando nulla ripiega sui propri piloti.

Il mod confronta la griglia reale con quella che ha scritto, in pista, a ogni gara. Gli servono almeno quattro vetture giudicabili — la tua e la safety car non contano — e protesta solo quando meno della metà sono nostre, così una griglia corta o un generico isolato non ti mettono in allarme. Quando protesta scrive nel registro di supporto quale delle due cause è, i nomi dei piloti intrusi e il rimedio. **Settings** → **Support** → **Activity log** ha il pulsante **View log**, che apre la cartella dei registri.

## Se qualcosa non torna

- **«Lo stesso pilota è in griglia due volte»** - in una classe di carriera ogni persona compare una volta sola, e in un weekend multiclasse chi corre già in una classe più veloce viene escluso da quella più lenta. In classifica un pilota segna una volta per round, con il suo risultato migliore, per quante volte compaia in griglia. Una classe che la carriera non fa mai correre non ha dietro un campionato: la sua griglia ripete un gruppetto ristretto sulle livree disponibili e aggiunge un numero per rendere unici i nomi, ed è da lì che arriva un doppione con un numero dietro.
- **«I nomi in gara non sono quelli che mostra l'app»** - il gioco sta correndo la griglia che ha letto all'avvio. Riavvia Automobilista 2 dall'app. Se i nomi in pista sono i piloti del gioco e non i nostri, la griglia è stata scartata: vedi la tabella qui sopra.
- **«Un rivale compare come codice invece che come nome»** - è un pilota che il mondo ha inventato per coprire un sedile lasciato libero da un ritiro, quindi appare dalla tua seconda stagione. La costruzione del suo nome è fallita. Segnalalo indicando stagione e serie.
- **«L'app annunciava una griglia e ne è arrivata un'altra»** - controlla, in quest'ordine: se il gioco è stato riavviato dopo la tua ultima firma, se **Most cars on track** è stato cambiato dopo l'ultimo lancio, e se la classe è una di quelle in cui il gioco ha sostituito i nostri piloti con i suoi.
- **«L'aggressività è su Low e mi tagliano lo stesso la strada»** - **Low** rimappa quanto attacca il gruppo; non spegne l'attacco, e nessun rivale è scritto passivo. Gli errori sono una manopola a parte, e nelle categorie basse sono al massimo di proposito. Per usare i tuoi numeri, porta la riga **AI difficulty** di **Settings** → **Race setup** → **Auto or Inherited** su **Inherited**.
- **«Tutti i rivali attaccano allo stesso modo»** - **AI aggression** è su **High** o su **Max**. Sopra **Medium** il gioco appiattisce il carattere dei singoli.
- **«Restore originals non parte»** - Automobilista 2 dev'essere completamente chiuso, e il pulsante chiede conferma. Se ti dice che il gioco è in esecuzione quando pensi di no, chiudilo da Steam e riprova.
- **«Ho ripristinato i miei file e le griglie del mod sono tornate»** - premere **Play** le riscrive. È il ripristino che funziona come previsto; per toglierle in modo permanente bisogna disinstallare.
- **«Le vetture IA si fermano in pista senza benzina»** - le cause sono due. Un divieto di rifornimento vincola anche l'IA, e dovrebbe esistere solo nelle serie in cui il regolamento reale lo vietava; altrove, segnala la serie. Altrimenti controlla **Fuel Usage** nelle **Options** → **Gameplay** di Automobilista 2: un moltiplicatore alto rimasto da un'altra sessione svuota tutti i serbatoi, il tuo compreso.
- **«Tutto il gruppo si ferma allo stesso giro»** - non dovrebbe. Bersaglio di consumo e passaggio alle gomme da pioggia sono per pilota. Segnala la classe.

## Vedi anche

- [Difficoltà e IA adattiva](IT-Difficulty-And-Adaptive-AI)
- [Il mondo vivo](IT-The-Living-World)
- [Paddock](IT-Paddock)
- [Tempi di gara](IT-Times)
- [Livree e pacchetti di skin](IT-Skins-And-Liveries)
- [DLC e contenuti mancanti](IT-DLC-And-Missing-Content)
- [Meteo e formato di gara](IT-Weather-And-Race-Format)
- [Settings](IT-Settings)
- [Aggiornare e disinstallare](IT-Updating-And-Uninstalling)
- [Risoluzione dei problemi](IT-Troubleshooting)
- [Glossario](IT-Glossary)

---

[English](Rivals-And-Grids) · [Español](ES-Rivals-And-Grids) · [Português](PT-Rivals-And-Grids) · **Italiano** · [Deutsch](DE-Rivals-And-Grids) · [Français](FR-Rivals-And-Grids) · [Русский](RU-Rivals-And-Grids) · [한국어](KO-Rivals-And-Grids)

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
