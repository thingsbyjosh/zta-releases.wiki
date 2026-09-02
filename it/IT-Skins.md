# Skins

La scheda che elenca i pacchetti di livree per Automobilista 2, ti dice quali di quelli il tuo gioco ha già e ne installa uno da un file che trascini sulla finestra.

## Che cos'è questa schermata

**Skins** sta fra **Garage** e **Settings** nella colonna di sinistra. La dicitura sopra il titolo dice ancora **SETTINGS · CONTENT**, residuo di quando questa parte viveva dentro **Settings**; adesso è una scheda a sé.

Il titolo è **Recommended liveries**, e la riga sotto — **install opens the entry on overtake.gg — auto-download coming later** — è il riassunto onesto della schermata: il pulsante di installazione apre la pagina del pacchetto su overtake.gg, e il download automatico arriverà più avanti. Fa due cose: ti indica i pacchetti che vale la pena avere e scompatta nel tuo gioco uno che hai già scaricato. La griglia è una selezione che curiamo noi, non una ricerca su tutto ciò che è mai stato pubblicato.

Qui non si spendono crediti. Mentre l'elenco viene letto, al centro della schermata compare **Loading…**.

## Come si legge una scheda

Ogni scheda è un pacchetto.

L'immagine è una macchina di quel pacchetto, e non sempre quella di punta. Viene scelta fra le vetture che il pacchetto copre, preferendo una che sul tuo PC abbia una foto; safety car, pace car e auto mediche vengono saltate finché ce n'è un'altra qualsiasi, ed è per questo che un pacchetto che ne contiene una non si presenta con quella. Nell'angolo in alto a sinistra c'è la classe in maiuscolo — **GT3 GEN 2**, **LMDH**, **F-RETRO GEN 1** — con un **+1** in coda quando il pacchetto copre una seconda classe.

Sotto l'immagine: il titolo, poi quante livree contiene e chi l'ha fatto, nella forma **36 liveries · by {author}**. Una risorsa che è una singola livrea invece di un pacchetto dice **individual livery** al posto del conteggio.

Sotto ancora, una fila di etichette. Un pacchetto che copre più di una classe ne prende una per classe. Poi la stagione, di solito un anno e a volte un intervallo come **1997-1998**; una serie non legata a una stagione sola, o non legata affatto alla realtà, porta lì una parola al posto dell'anno.

La striscia in fondo alla scheda:

| Che cosa vedi | Che cosa significa |
|---|---|
| **INSTALL ↗** | Il tuo gioco non ce l'ha. Il pulsante apre la pagina del pacchetto su overtake.gg, dove il file lo scarichi tu. |
| **OPENED ✓** | Quel pulsante l'hai già premuto, in questa visita. È un promemoria, non uno stato: esci dalla scheda e torna a **INSTALL ↗**. |
| **28/28** e **INSTALLED** | Il tuo gioco ha questo pacchetto. La cifra verde è quante delle sue livree sono state trovate, sul totale che contiene. |
| **NO PREVIEW** sopra un rombo | Sul tuo PC non esiste nessuna foto di quella macchina. Il pacchetto sta bene; manca l'immagine. |

## Trovare un pacchetto

Il campo di ricerca, **Search liveries, teams, series…**, cerca nel titolo del pacchetto, nell'autore e nella classe. Scrivi `gt3` e rispondono tutti i pacchetti GT3.

I pulsanti accanto filtrano per classe: **ALL**, poi un pulsante per ogni classe presente nell'elenco. A destra, **{shown} of {total}** conta quello che è a schermo rispetto a quello che i filtri hanno lasciato passare. Quando non corrisponde niente la griglia viene sostituita da **No results**, e sotto la griglia compare un pulsante **Load more** quando l'elenco filtrato è più lungo di una pagina.

I pacchetti che il tuo gioco ha già vengono ordinati in cima; gli altri seguono per titolo.

## Procurarsi il file

Per adesso l'app non scarica niente al posto tuo. **INSTALL ↗** apre nel browser la pagina del pacchetto su overtake.gg, e l'archivio te lo prendi da lì a mano.

## Installarlo

La fascia sotto il titolo dice **Drag a skin pack (.zip / .rar / .7z) here to install it**, e sotto **You can drop the file anywhere in this window**. Quella seconda riga va presa alla lettera: finché sei su questa scheda, va bene un punto qualsiasi della finestra. Trascina sopra il file e la fascia si accende e diventa **Drop to install**. Lascia cadere un file alla volta: se ne trascini diversi insieme viene letto solo il primo, e mentre un'installazione è già in corso un nuovo file trascinato viene ignorato.

Si prende la schermata un pannello intitolato **Install skin pack**:

1. **Analyzing pack…** mentre l'archivio viene scompattato in una cartella temporanea. Nel gioco non è ancora stato scritto niente.
2. **{n} cars in this pack**, poi una riga per macchina con accanto **{n} liveries**. Le righe usano i nomi che il gioco dà alle vetture, tipo `bmw_m4_gt3`: è così che verifichi che il pacchetto copra la macchina che volevi.
3. Se l'archivio porta con sé anche piloti IA: **This pack also bundles AI drivers — only the skins are installed; your career manages the drivers.** Cioè vengono installate solo le skin, perché i piloti li gestisce la tua carriera.
4. **Install** scrive. **Cancel**, o un clic fuori dal pannello, butta via tutto — ma non mentre sta lavorando.
5. **Installing {n} cars…**, poi **Installed · restart AMS2 to see it** in verde, all'estremità destra della fascia.

Quello che viene copiato sono le cartelle delle vetture sotto l'albero `Overrides` dell'archivio, dentro la cartella `Vehicles\Textures\CustomLiveries\Overrides` della tua installazione di AMS2, una cartella per macchina. Tutto ciò che l'archivio tiene fuori da quell'albero resta nell'archivio: file leggimi, schermate e soprattutto i file dei piloti IA del pacchetto, che litigherebbero con le griglie che scrive la tua carriera. Ogni installazione viene annotata nel registro delle attività, quindi compare in una segnalazione di errore: **Settings** → **Support** → **Activity log** → **View log**.

**Install** compare solo quando l'archivio ha l'aspetto di un pacchetto di skin. Quando non ce l'ha, il pannello lo dice e l'unica uscita è **Cancel**.

Per scompattare serve 7-Zip. L'app ne porta con sé una copia e in seconda battuta usa quello già presente sul PC. Quando non c'è nessuno dei due ottieni **Unpacking the file needs 7-Zip, and it was not found on this PC. Install it and drop the pack again.**, con un pulsante **Get 7-Zip** che apre la pagina di download nel browser. Non è stato scritto niente: quando ce l'hai, trascina di nuovo il pacchetto.

## Riavvia il gioco, poi riguarda

Automobilista 2 legge le livree quando parte, e così fa il mod. Installa un pacchetto a sessione avviata e il gioco in cui sei non l'ha visto. È tutto quello che vuol dire **Installed · restart AMS2 to see it**.

Riavvia il gioco e arrivano tre cose insieme: in pista le macchine portano la nuova livrea, la scheda qui diventa **INSTALLED** con il suo conteggio, e le foto vere iniziano a sostituire quelle di fabbrica. Quelle foto vengono costruite in secondo piano dalle immagini di anteprima del pacchetto stesso, appena l'app si ricollega al gioco, e le schermate si aggiornano da sole: questa scheda, il **Garage**, il selettore **LIVERY** della pre-gara, **Memories**. Le offerte in **Market** e le schede dei volanti in **Paddock** disegnano ancora la livrea di fabbrica: lì è solo l'immagine a essere vecchia, la macchina e il volante dietro sono quelli giusti.

Una livrea il cui override non dichiara nessuna immagine di anteprima non dà all'app niente da disegnare, quindi tiene la foto di fabbrica mentre in pista la macchina porta la tua.

## Che cosa cambia un pacchetto, e che cosa no

Cambia l'aspetto delle macchine. Tutto qui.

In pista, la griglia prende i nomi veri che quelle livree portano, e ogni pilota finisce nella macchina che porta il suo nome: niente più piloti trovati nei colori di una squadra rivale solo perché la casella di fabbrica capitava lì. Fanno eccezione i piloti che la tua carriera ha già spostato: quando il mercato mette qualcuno su un volante, quel qualcuno si tiene la macchina di quel volante, perché quel trasferimento è proprio la cosa che devi vedere.

Non rinomina le squadre, non cambia chi ti si schiera accanto, non aggiunge né toglie macchine o livree, e non tocca i tuoi crediti, il tuo Rating o i tuoi punti di reputazione. Questi ultimi due sono la coppia che l'app rende facile confondere: il numero a quattro cifre dietro l'etichetta **REP** nell'angolo in alto a destra è il tuo **Rating**, non i punti di reputazione. L'etichetta è al posto sbagliato e verrà corretta; [Glossario](IT-Glossary) mette i due numeri uno accanto all'altro.

I pacchetti che hai installato a mano, fuori da questa schermata, valgono esattamente uguale. Il mod legge la cartella delle livree del gioco, non questo catalogo, quindi qualunque cosa stia lì dentro compare nelle foto e nei nomi in griglia. Quello che non farà è accendere una scheda qui, perché una scheda per quel pacchetto potrebbe non esistere. [Livree e pacchetti di skin](IT-Skins-And-Liveries) parla delle tue livree e di che cos'è una livrea dentro la carriera.

## Che cosa controlla davvero il contrassegno INSTALLED

È severo di proposito. Un pacchetto risulta presente solo quando le livree nel tuo gioco portano esattamente i nomi che quel pacchetto distribuisce, esattamente nelle caselle in cui li distribuisce. Per questo il conteggio può dire **19/28**: diciannove delle sue livree sono a posto e nove no, di solito perché un pacchetto successivo per la stessa macchina ne ha sovrascritto una parte.

Due pacchetti per la stessa macchina spesso condividono qualche nome: lo stesso pilota, lo stesso numero, a due stagioni di distanza. Un nome condiviso viene attribuito a quello dei due che corrisponde a più livree davvero presenti nel gioco, cioè a quello che hai installato; l'altro resta senza niente da rivendicare e senza contrassegno. È il motivo per cui installare un pacchetto 2025 non accende quello del 2024.

Leggi il conteggio, non il contrassegno. **19/28** ti dice esattamente fin dove è arrivato il pacchetto.

## Rimuovere un pacchetto

Qui non c'è nessun pulsante di disinstallazione. Cancella la cartella di quella macchina da `Vehicles\Textures\CustomLiveries\Overrides` nella tua installazione di AMS2 e riavvia il gioco; la vettura torna alle sue livree di fabbrica.

**Restore originals**, in basso a sinistra nella schermata con il pulsante **Play**, è un'altra cosa. Ti restituisce i tuoi file di griglia IA e toglie quelli che scrive il mod. Alle livree installate non fa niente.

## Se qualcosa sembra sbagliato

- **«Ho installato un pacchetto e le macchine sono uguali»** - Automobilista 2 legge le livree all'avvio. Chiudi il gioco e riavvialo con **Play**, nel pannello **Session** su **Hub**.
- **«Ho riavviato e la scheda continua a non dire INSTALLED»** - le livree nel tuo gioco non portano i nomi che quel pacchetto distribuisce. Controlla di aver trascinato l'archivio giusto, e che sopra non sia finito un secondo pacchetto per la stessa macchina.
- **«Dice 12/31 invece di 31/31»** - solo una parte delle livree di quel pacchetto è a posto. Il motivo abituale è un altro pacchetto per la stessa macchina installato dopo.
- **«Ho due pacchetti per la stessa macchina e solo uno dice INSTALLED»** - il contrassegno va a quello che corrisponde a più livree fra le tue. È quello che il tuo gioco sta usando.
- **«Dice che il file non sembra un pacchetto di skin per AMS2»** - dentro non c'è nessun albero `Overrides`. Certi download sono un file leggimi o un manuale, e certi hanno un secondo archivio dentro: scompatta quello a mano e trascina il file interno.
- **«Per scompattare serve 7-Zip»** - premi **Get 7-Zip**, installalo, poi trascina di nuovo il pacchetto. Nel gioco non è stato scritto niente.
- **«Couldn't install: game install path not configured»** - l'app non sa dove sta AMS2. Quella cartella si sceglie una volta sola, nella procedura di primo avvio. Vedi [Agganciarsi ad AMS2](IT-Linking-With-AMS2).
- **«Ho trascinato il file e non è successo niente»** - deve essere un **.zip**, un **.rar** o un **.7z**, e devi essere sulla scheda **Skins**. Le altre schede non lo ascoltano.
- **«La scheda dice NO PREVIEW»** - sul tuo PC non esiste una foto di quella macchina. **Settings** → **Game assets** → **Regenerate** costruisce quelle che mancano dalla tua installazione di AMS2. Se la macchina è di un DLC che non possiedi, non c'è niente da cui costruirle: vedi [DLC e contenuti mancanti](IT-DLC-And-Missing-Content).
- **«La scheda mostra una macchina che non è nel titolo»** - la foto è una vettura fra quelle del pacchetto, scelta perché ha un'immagine. Apri la pagina del pacchetto per vedere l'insieme completo.
- **«L'etichetta dell'anno dice varios o ficticio»** - il pacchetto non è legato a una stagione sola: più anni, oppure livree di fantasia. Il catalogo porta quelle due parole non tradotte.
- **«Tutta la griglia dice No results e non ho scritto niente»** - il catalogo non si è caricato. Premi **ALL** per azzerare il filtro delle classi; se resta vuota, segnalalo allegando il registro da **Settings** → **Support**.
- **«Il fumetto del tutorial dice che qui posso comprare livree»** - il fumetto **Catalog** è sbagliato; in questa schermata non si compra niente. Scegliere che livrea porta la tua macchina è gratis, e si fa nella pre-gara. Quello che lì costa crediti è la macchina. Vedi [La schermata di pre-gara](IT-Pre-Race).
- **«La dicitura dice SETTINGS · CONTENT ma non sono in Settings»** - è un'etichetta rimasta indietro. Questa schermata stava lì.
- **«Dopo aver installato un pacchetto i miei rivali sono usciti con nomi generici»** - il pacchetto ha rinominato caselle su cui la griglia contava, e il gioco ha lasciato cadere la voce di griglia di quella macchina senza dirlo. Che cosa farci sta in [Rivali e griglie](IT-Rivals-And-Grids).

## Vedi anche

- [Livree e pacchetti di skin](IT-Skins-And-Liveries)
- [Garage](IT-Garage)
- [La schermata di pre-gara](IT-Pre-Race)
- [Rivali e griglie](IT-Rivals-And-Grids)
- [Glossario](IT-Glossary)
- [Settings](IT-Settings)
- [Agganciarsi ad AMS2](IT-Linking-With-AMS2)
- [DLC e contenuti mancanti](IT-DLC-And-Missing-Content)

---

[English](Skins) · [Español](ES-Skins) · [Português](PT-Skins) · **Italiano** · [Deutsch](DE-Skins) · [Français](FR-Skins) · [Русский](RU-Skins) · [한국어](KO-Skins)

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
