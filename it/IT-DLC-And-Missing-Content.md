# DLC e contenuti mancanti

Cosa fa la carriera con i pacchetti di Automobilista 2 che non possiedi, e come controllare quello che crede tu abbia.

## Non ti serve nessuno di loro

Zero to Apex è fatto per girare su AMS2 base. In **Tree** (l'albero delle categorie) 27 delle 102 schede portano l'etichetta viola **DLC**; le altre 75 categorie girano su contenuto che il gioco ti ha già dato. Puoi salire tutti e sette i livelli, vincere campionati e ritirarti senza comprare un pacchetto.

Un contenuto mancante non ferma mai la carriera: la devia. Un round su un circuito che non hai si sposta su un altro circuito. Una categoria senza nemmeno un'auto utilizzabile si blocca, e la scala prosegue aggirandola. Gli eventi speciali sono l'unico posto in cui non ci si sposta e non si devia.

Due cose da tenere ferme prima di tutto il resto. L'etichetta **DLC** su una scheda di **Tree** è un dato di fatto sulla categoria — *questo è contenuto a pagamento* — e non controlla mai se lo possiedi, quindi sta lì in ogni caso. E un pacchetto che possiedi ma non hai mai installato conta come mancante: la carriera legge la tua installazione, non le tue ricevute.

## Dove l'app ti dice cosa ha trovato

**Settings** → **Content & DLC** → **Manage**. La riga in **Settings** dice *Packs detected in your AMS2 install. Disable one to simulate it missing* — i pacchetti rilevati nella tua installazione di AMS2, e disattivandone uno puoi simulare che manchi.

La finestra elenca tutti i pacchetti, uno per riga: il nome del pacchetto, poi **Track pack** (pacchetto di piste), **Car pack** (pacchetto di auto) o **Cars & tracks** (auto e piste), poi **Detected** o **Not detected**, poi tre pulsanti.

| Pulsante | Cosa fa |
|---|---|
| **Auto** | L'impostazione predefinita. Il pacchetto segue quello che l'app trova nella tua installazione, e la riga dice da che parte è andata: **on by detection** o **off by detection**. |
| **On** | Stai dicendo all'app che ce l'hai, qualunque cosa pensi lei. |
| **Off** | Stai dicendo all'app di giocare come se tu non ce l'avessi. |

La nota sotto il titolo dice la stessa cosa: *Auto follows what the app finds in your install. On and Off are your own call and stay put through game updates* — **Auto** segue quello che l'app trova, mentre **On** e **Off** sono una tua decisione e restano al loro posto anche attraverso gli aggiornamenti del gioco. Un **On** o un **Off** è tuo finché non rimetti la riga su **Auto**: né una patch del gioco né un nuovo rilevamento lo scavalcano.

L'app può leggere la tua installazione solo mentre AMS2 è in esecuzione, quindi un impianto appena montato parte senza sapere niente e lo dice: **Waiting for the game catalog — launch AMS2 once to detect your content.** Finché quella riga è su, ogni pacchetto risulta **Not detected** e nella carriera non viene bloccato né sostituito niente: senza prove, l'app non blocca nulla. Avvia AMS2 e lascialo un minuto o due sui menu; se al ritorno la riga è ancora lì, apri una volta la schermata Custom Race del gioco, che è quello che lo fa caricare le liste complete di auto e piste. Una volta viste, se le ricorda, e ogni avvio successivo dell'app le sa già.

Riaprire **Manage** ripete la domanda. La lettura non viene congelata al momento del collegamento, quindi se hai aperto la finestra pochi secondi dopo l'avvio del gioco e ti sembrava sbagliata, premi **Close** e riaprila.

## Rilevato non vuol dire posseduto

AMS2 mette i file di tutti i pacchetti in tutte le installazioni. Comprare un pacchetto è quello che lo sblocca nei menu del gioco, non quello che lo scarica. Quindi «i file sono sul disco» ti accrediterebbe l'intero negozio, ed è per questo che l'app chiede anche a Steam quali pacchetti sono sul tuo account.

Quando Steam risponde che un pacchetto non è tuo, la riga porta un **Not in your Steam account** ambra sotto il nome del pacchetto e il suo contenuto viene trattato come mancante, anche quando la stessa riga dice **Detected**, perché la presenza dei file è esattamente il motivo per cui quel controllo esiste. Aver comprato un singolo circuito venduto a parte dentro un pacchetto più grande conta: quell'acquisto ti accredita la sua parte del pacchetto.

Su quelle righe il pulsante **On** è grigio. Passandoci sopra spiega perché: *Steam says this pack is not on your account, so it cannot be turned on. Its circuits are replaced by ones you own* — Steam dice che il pacchetto non è sul tuo account, quindi non può essere attivato, e i suoi circuiti vengono sostituiti con quelli che possiedi. La proprietà è la risposta di Steam, non un interruttore di questa app, quindi qui non c'è nessun pulsante che ti faccia correre contenuti che non hai comprato. **Auto** e **Off** su quelle righe funzionano lo stesso.

Quel blocco scatta solo su un *no* chiaro. Se Steam non risponde — l'app non riesce a raggiungerlo, oppure quel pacchetto non ha niente da verificare — l'app non afferma nulla, **Auto** torna a seguire il solo rilevamento e **On** torna premibile. È il caso che conta se possiedi un pacchetto tramite la condivisione familiare o un secondo account e l'app non lo vede: senza risposta l'interruttore resta in mano tua, e resta dove lo metti.

## Un pacchetto di piste che non hai

Il round si sposta invece di sparire. Sulla sua scheda in **Race** (il calendario delle gare) compare un piccolo **⇄ swapped** accanto al nome del circuito, e passandoci sopra ti racconta tutta la storia: *Runs here instead of* il circuito originale, *— that circuit belongs to* il pacchetto, *which is not on your Steam account.* **Championships** elenca la stessa pista di riserva su quel round, così le due schermate concordano. Il distintivo lo vedi comunque sia sparito il circuito, compreso il caso di un pacchetto che hai messo tu su **Off**.

La pista di riserva è scelta, non casuale, e lo stesso round riceve sempre la stessa. L'app cerca prima lo stesso impianto in un'epoca che possiedi — una versione più vecchia o più recente di quel circuito va bene, e prende quella più vicina all'epoca della serie — poi un tracciato qualunque di quell'impianto. Se non trova niente prende un altro circuito dello stesso tipo: un permanente si sostituisce con un permanente, un ovale con un ovale, un kartodromo con un kartodromo, e preferisce uno di rango simile sullo stesso continente prima di preoccuparsi di epoca e nazione. I tracciati mostruosi, il Nordschleife e la Gesamtstrecke completa, non vengono mai usati come riserva per il round di qualcun altro: si corrono quando il calendario li chiede davvero.

Cambia solo l'impianto. Data, formato, lunghezza di gara, dimensione della griglia, punti e premio restano quelli che il campionato ha scritto. Quando un fine settimana fa correre più classi insieme, l'intero fine settimana si sposta su un'unica pista di riserva, così un appuntamento multiclasse non finisce mai spaccato su due circuiti.

Quando non c'è niente di adatto installato, il round si blocca. La sua pastiglia di stato dice **Locked**, la scheda porta **Requires DLC** seguito dal nome del pacchetto, e non ci si entra. Il filtro **Locked** in cima a **Race** li raccoglie tutti. Quel blocco vive in **Race**: **Championships** è una vista informativa e continua a stampare il nome originale del circuito di quel round.

## Un pacchetto di auto che non hai

Le auto non vengono sostituite. Se una categoria resta senza nemmeno un'auto utilizzabile, si blocca l'intera serie — tutti i round, tutta la stagione — marcati **Locked** e **Requires DLC** con il pacchetto che serve. Questo controllo viene prima di quello sui circuiti, quindi una serie bloccata per le auto resta bloccata ovunque dovesse correre.

Quel blocco arriva più lontano del calendario. **Market** smette di offrire sedili in quella serie, perché un'offerta che non potresti correre è una trappola, e nemmeno una promozione dal vivaio ti ci porta dentro. Spariscono anche i rivali del pacchetto: una griglia viene costruita solo con i modelli che puoi usare, quindi un'auto che ti manca non ti si schiera mai accanto.

Se una categoria conserva una parte delle sue auto, non si blocca niente. La griglia usa semplicemente quelle che hai.

Due sfumature vale la pena conoscerle. Mettere un pacchetto su **Off** toglie esattamente le auto che quel pacchetto vende, quindi disattivare un pacchetto che aggiunge una sola auto a una categoria altrimenti base toglie quell'unica auto e lascia stare la categoria. E dove più pacchetti alimentano la stessa categoria — le classi di vertice sono così — una risposta *non è tuo* da parte di Steam non ne tira fuori le auto, perché non è possibile sapere da quale pacchetto vengano le auto di una categoria condivisa e si finirebbe per togliere auto che possiedi.

## Gli eventi speciali

Un evento è il suo circuito e la sua auto, quindi non gli viene sostituito niente. Il controllo avviene prima che tu entri, non mentre la gara viene preparata.

Sulla scheda nella griglia degli eventi, dove un evento in corso direbbe **ENTER**, uno bloccato dice invece **NEEDS** più il nome del pacchetto, e la scheda non si apre. Quando l'app sa che manca qualcosa ma non riesce a dare un nome al prodotto, dice **MISSING CONTENT**. Lo stesso blocco compare sull'anteprima dell'evento in **Hub**.

Se arrivi alla schermata di pre-gara dell'evento, te lo spiega per esteso: **You need {pack}**, con *This event runs on content you don't own yet: {pack}. Once you have it, the event opens up on its own.* La versione senza nome dice **Missing content** — *This event runs on content you don't have installed.*

Un evento multiclasse è bloccato solo se non hai un'auto per nessuna delle sue classi. Se ne hai una per una di loro, entri e corri quella; la classe che ti manca resta fuori dalla griglia.

## Provare un pacchetto prima di comprarlo

È a questo che serve **Off**. Metti un pacchetto su **Off** e la carriera si comporta esattamente come per chi non lo possiede: i suoi circuiti vengono sostituiti, le sue serie si bloccano, le sue auto spariscono dalle griglie. Corri una stagione così per vedere quanto calendario ti perderesti davvero, poi rimetti la riga su **Auto** e torna tutto.

Le tue scelte vivono con l'app, non con la carriera, quindi sopravvivono a un aggiornamento del gioco e si leggono uguali da qualunque profilo.

## Quando un'auto sparisce dal Garage

Prima che AMS2 sia stato avviato almeno una volta, l'app non filtra niente, quindi **Garage** e le liste delle auto mostrano il catalogo completo. La prima volta che l'app legge la tua installazione, tutto quello che decide non sia utilizzabile esce da ogni elenco in cui compariva, **Garage** compreso. La riga sotto il titolo, **{n} owned · {m} classes**, scende insieme, e un garage rimasto vuoto mostra **You need a car in this class**.

Le cause sono tre, e **Settings** → **Content & DLC** ti dice quale:

- Il pacchetto dell'auto dice **Not detected**. AMS2 non elenca più quell'auto, il che di solito significa verificare o reinstallare i file di gioco.
- La riga dice **Not in your Steam account**. I file ci sono ma il tuo account non possiede il pacchetto.
- Quel pacchetto l'hai messo su **Off** tu.

L'auto non è venduta, non è persa e non è rimborsata. La proprietà vive nel salvataggio della tua carriera, intatta. Installa il pacchetto, compralo, o rimetti la riga su **On** dove è consentito, e l'auto torna sullo scaffale con la stessa livrea che le avevi dato. Nel salvataggio non si muove nient'altro, né in un senso né nell'altro.

## Se qualcosa non torna

- **«Un round si corre su un circuito che non è nel calendario del campionato»** — non hai quello originale. Passa sopra il distintivo **⇄ swapped** accanto al nome del circuito per vedere quale sostituisce e quale pacchetto voleva.
- **«Tutti i round di una serie dicono Requires DLC»** — è il blocco delle auto, non quello delle piste: la categoria non ha nemmeno un'auto utilizzabile. Il nome del pacchetto è sul distintivo.
- **«Un pacchetto che possiedo dice Not detected»** — l'app non ha ancora letto la tua installazione, oppure AMS2 non lo sta elencando. Avvia AMS2, lascialo arrivare ai menu, apri una volta la sua schermata Custom Race e torna. Se continua a dire **Not detected**, metti la riga su **On**.
- **«Una riga dice Detected e Not in your Steam account allo stesso tempo»** — i file sono installati, l'acquisto non è sul tuo account. AMS2 consegna a tutti i file di ogni pacchetto, quindi quella coppia è l'aspetto normale di un pacchetto che non hai comprato.
- **«Il pulsante On non si preme»** — Steam ha risposto che il pacchetto non è sul tuo account, e qui nessun interruttore scavalca quella risposta. Compra il pacchetto, oppure usa **Off** e **Auto**, che su quella riga funzionano.
- **«Un pacchetto è su On e il suo contenuto è sparito lo stesso»** — stessa cosa: dopo che l'avevi impostato, la riga ha raccolto un *non è tuo* da Steam. Premi **Auto** per rimettere in ordine la riga.
- **«Ho comprato il pacchetto e il round è ancora bloccato»** — l'app legge la tua installazione e interroga Steam mentre AMS2 è in esecuzione. Avvia il gioco una volta perché raccolga il contenuto nuovo, poi riapri **Manage** e controlla che la riga dica **Detected** senza la riga ambra.
- **«Un'auto è sparita dal mio Garage»** — vedi la sezione qui sopra. È ancora nel tuo salvataggio e torna insieme al suo pacchetto.
- **«Tree mostra l'etichetta DLC su una categoria che possiedo»** — quell'etichetta dice che la categoria è contenuto a pagamento e non controlla mai la tua installazione. La schermata che sa cosa hai è **Settings** → **Content & DLC**.
- **«Un evento speciale non mi fa entrare, ma un round normale su quel circuito funziona»** — i round normali ricevono una pista di riserva, gli eventi no. Un evento è il suo circuito e la sua auto.
- **«All'inizio non era bloccato niente e adesso si bloccano dei round»** — a quel primo avvio l'app non aveva ancora visto la tua installazione, quindi non bloccava nulla. Quello che vedi adesso è la situazione vera.
- **«Championships mostra ancora il circuito originale per un round che Race dà per Locked»** — quella vista stampa il calendario come è stato scritto. Il blocco, e l'iscrizione, vivono in **Race**.
- **«Ho messo un pacchetto su Off e vorrei indietro tutto»** — rimetti la riga su **Auto**. Il rilevamento riprende il comando e le sostituzioni e i blocchi che quella scelta aveva causato spariscono.

## Vedi anche

- [Tree](IT-Tree)
- [Race](IT-Race)
- [Championships](IT-Championships)
- [Garage](IT-Garage)
- [Settings](IT-Settings)
- [Gli eventi speciali](IT-Special-Events)
- [I circuiti inventati](IT-Fictional-Tracks)
- [Serie ed epoche](IT-Series-And-Eras)
- [Rivali e griglie](IT-Rivals-And-Grids)
- [Il mercato piloti](IT-The-Driver-Market)
- [Risoluzione dei problemi](IT-Troubleshooting)

---

[English](DLC-And-Missing-Content) · [Español](ES-DLC-And-Missing-Content) · [Português](PT-DLC-And-Missing-Content) · **Italiano** · [Deutsch](DE-DLC-And-Missing-Content) · [Français](FR-DLC-And-Missing-Content) · [Русский](RU-DLC-And-Missing-Content) · [한국어](KO-DLC-And-Missing-Content)

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
