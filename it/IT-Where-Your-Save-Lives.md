# Dove vive il tuo salvataggio

Tutto quello che Zero to Apex scrive su di te sta in una sola cartella del tuo PC, e ognuna delle tue carriere è una cartella a sé lì dentro.

## La cartella

`%LOCALAPPDATA%\ZeroToApex`. Incollalo nella barra degli indirizzi di una qualsiasi finestra di Esplora risorse e si apre; per esteso è `C:\Users\<il tuo nome>\AppData\Local\ZeroToApex`. La scorciatoia da dentro l'app è **Settings** → **Support** → **View log**, che apre la sottocartella `logs` di quello stesso posto. Sali di un livello e hai davanti tutto quanto.

| Dentro | Che cosa contiene |
|---|---|
| `saves\profiles\` | Una cartella per carriera. È la parte che vale la pena salvare. |
| `saves\active_profile.txt` | Quale di quelle carriere viene caricata la prossima volta che giochi. |
| `config.json` | Le impostazioni che appartengono all'app e non a una carriera: lingua, dov'è installato AMS2, il pannello del visore, **Most cars on track**. |
| `account.json` | Il collegamento a Patreon, così **Settings** → **Account** non te lo richiede a ogni avvio. |
| `logs\` | `zta_support.log` e `zta_engine.log`, i due file da allegare quando segnali un problema. Vengono ruotati quando diventano grossi, così la cartella non cresce all'infinito. Se l'app muore in avvio ci lascia anche un terzo file, `app_panic.log`. |
| `data\` | Foto delle auto, mappe dei circuiti, calendari, serie e catalogo delle skin. Anche gli eventi speciali scaricati da internet, tenuti qui perché funzionino anche senza connessione. L'app aggiorna da sola calendari, serie e livree consigliate la prima volta che la apri dopo un aggiornamento. |
| `cache\` | Quello che il mod ha capito sul contenuto installato nella tua copia di AMS2, più le tue scelte pacchetto per pacchetto in **Settings** → **Content & DLC**. |
| `telemetry_queue.json` | Le gare che non è stato possibile inviare quando sono finite, in attesa che la connessione torni. Metti **Share race data** → **Send race data** su **Off** e quello che era in attesa viene cancellato invece che inviato. |

Solo `saves\` è insostituibile. Tutto il resto l'app lo ricostruisce: cancella `config.json` e la procedura di benvenuto riparte, cancella `data\` e **Settings** → **Game assets** → **Regenerate** rimette le immagini. Cancellare `cache\` ti costa soltanto le scelte sui pacchetti, che tornano su **Auto**.

## Tre carriere, tre cartelle

La finestra Play, prima che si agganci ad AMS2, mostra **Driver profile** con tre slot. Uno slot pieno è una carriera, quella che stai giocando è contrassegnata **Active**, e **Play** resta disattivato finché non ne scegli una — *Pick a career, or create one, to start*. Uno slot vuoto è un pulsante **New career** con un grande **+**; premendolo lo slot diventa la scelta del **Career pace**, il ritmo di carriera, fra **Easy**, **Normal** e **Hard**, e sceglierne uno crea la carriera e la chiama **Save 1**, **Save 2** o **Save 3**. Quel ritmo è fisso per tutta la vita di quella carriera. **Easy** e **Hard** restano visibili dopo come una targhetta sullo slot; **Normal** è il valore predefinito e non mostra niente.

La ✕ nell'angolo di uno slot chiede **Delete this profile?**. Confermi con **Delete** e se ne va la cartella di quella carriera: soldi, contratti, campionati, registro gare, tutto. Non c'è annullamento e non c'è cestino.

**Settings** → **Profiles** fa le stesse tre cose mentre il gioco è agganciato — **Switch**, **Delete**, che chiede **Delete forever?**, e **Create**, che ti chiede di scrivere un nome invece di numerartelo — e ne aggiunge una che la finestra Play non ha: una carriera può essere creata in modalità **Sandbox**, *everything unlocked from the start plus 10,000,000 CR. No calibration race.*, tutto sbloccato dall'inizio più 10.000.000 di crediti e nessuna gara di calibrazione. In ogni caso il tetto è lo stesso: **Max 3 profiles — delete one to add another.**

Cambiare carriera riscrive le griglie IA, quindi **Settings** ti dice di riavviare AMS2 subito dopo. Le griglie in pista sono quelle che il gioco ha letto all'avvio.

## Che cosa appartiene a una carriera e che cosa no

La cartella di una carriera contiene i tuoi soldi e le tue auto con le livree in cui le hai comprate, il tuo contratto con obiettivi e anni rimasti, la tua posta, le trattative in corso, le contese per un sedile e le rivalità, le classifiche di ogni stagione che hai chiuso e il registro gare dietro a **Times**. Contiene anche il tuo Rating e i tuoi punti reputazione, che sono due numeri diversi.

Vale la pena saperlo prima di andarli a cercare lì dentro: l'angolo in alto a destra dell'app mostra l'etichetta **REP** seguita da un numero di quattro cifre, e **quel numero è il tuo Rating, non i tuoi punti reputazione**. L'etichetta è nel posto sbagliato e verrà corretta. I punti reputazione sono il numero più piccolo in **Market**, sotto **REPUTATION**. [Glossario](IT-Glossary) spiega qual è quale.

Anche alcune impostazioni vivono dentro la carriera, così possono essere diverse fra le tue tre: la difficoltà adattiva di ogni categoria, la tua scelta di **Weather source** e la regola **Safety car / Full Course Yellow**. Il resto — lingua, i percorsi ad AMS2, il pannello del visore, **Most cars on track**, la tua risposta su **Send race data**, il collegamento a Patreon — vale per tutta l'app ed è condiviso da tutte e tre le carriere.

I suggerimenti guidati sono un terzo caso ancora. Se li ricorda l'app stessa e non questa cartella, e per installazione anziché per carriera: iniziare una carriera nuova non li rimette in scena, e copiare la tua cartella su un altro PC non se li porta dietro. **Settings** → **Interface tutorial** → **Show again** li riporta tutti. Lo stesso vale per una manciata di preferenze dell'app che imposti fuori dalla procedura guidata, come **Auto-switch focus**.

## Quando viene scritto

Non c'è nessun pulsante di salvataggio. Il mod scrive ogni volta che qualcosa cambia — una gara registrata, un contratto firmato, una carta comprata, una difficoltà ritoccata — e scrive da dentro AMS2, quindi la tua carriera viene registrata solo mentre il gioco è agganciato. Prima del collegamento, l'app crea soltanto la cartella della carriera e annota lo slot che hai scelto.

Ogni scrittura passa da un file temporaneo e poi sostituisce il vecchio in un colpo solo, così una scrittura interrotta lascia intatto il salvataggio precedente invece di metà di uno nuovo. Un `career.sav.tmp` rimasto in una cartella di carriera è il segno visibile che la sostituzione non è andata a buon fine; l'**Activity log** lo dice a chiare lettere.

## Fare una copia, o spostarla su un altro PC

Chiudi AMS2, poi copia la cartella della carriera fuori da `saves\profiles\`. Quella cartella è tutta la carriera. Per ripristinarla, o per portarla su un'altra macchina, rimettila dentro `saves\profiles\` e comparirà come slot nella finestra Play al successivo avvio. La finestra disegna sempre e solo tre slot, quindi una quarta cartella semplicemente non viene mostrata: fai spazio prima.

Se la destinazione è un PC diverso, copia solo le cartelle delle carriere. L'intera cartella `ZeroToApex` si porta dietro `config.json`, e quel file contiene il percorso ad AMS2 sulla macchina da cui hai copiato; in **Settings** non c'è nessun campo per correggerlo dopo. Se hai copiato tutto e l'app non si aggancia mai al gioco, cancella `config.json` e rifai la procedura di benvenuto: le tue carriere non ne vengono toccate.

## Portare dentro una carriera da una versione più vecchia

L'ultimo passo della procedura di benvenuto, **Your career**, offre **Import existing save** — *Bring a career.sav from a previous build.*, porta dentro un `career.sav` da una versione precedente. Chiede la cartella che contiene il `career.sav`, non il file; scegli una cartella che non ne ha e mostra un errore restando sul passo.

Un salvataggio importato viene copiato nella cartella `saves\` e compare nella finestra Play come una carriera chiamata **Default**. La prima volta che scegli quello slot viene archiviata in una cartella di carriera tutta sua dentro `saves\profiles\`, come qualsiasi altra. I salvataggi delle versioni più vecchie vengono aggiornati mentre si caricano, tenendo la difficoltà per categoria, la modalità meteo, le bandiere gialle e i contratti.

## Che cosa scrive il mod fuori dalla propria cartella

La tua installazione di AMS2 e la tua cartella utente di AMS2.

Ci scrive le sue griglie IA in `UserData\CustomAIDrivers`, facendo una copia di sicurezza di qualsiasi tuo file debba spostare. **Settings** → **Game files** → **Restore originals** te li restituisce e toglie quelli del mod; chiudi prima AMS2, e aspettati che il mod riscriva le sue griglie la prossima volta che giochi. I pacchetti di skin che trascini sulla finestra finiscono negli override delle livree del gioco, e mai nella cartella IA, anche quando il pacchetto ne contiene una.

Il mod si carica inoltre tramite un `dinput8.dll` messo nella cartella di gioco. Viene ritirato quando chiudi l'app, Alt+F4 compreso, e lo toglie anche il disinstallatore — che è il motivo per cui il disinstallatore insiste per chiudere prima AMS2, visto che il gioco tiene quel file aperto mentre gira.

L'unico file che tocca fuori dall'installazione è la configurazione video del gioco, e solo se glielo chiedi: il **Fix it for me** della procedura di benvenuto mette AMS2 in finestra senza bordi per te e tiene una copia dell'originale lì accanto.

## Aggiornamenti, disinstallazione e il vecchio nome della cartella

Installare una versione nuova non tocca `saves\`. Le tue carriere sopravvivono agli aggiornamenti e alle reinstallazioni.

Il disinstallatore cancella le tue carriere solo se spunti l'opzione per cancellare i dati dell'applicazione. Lasciala non spuntata e la cartella resta lì per la prossima installazione. Spuntala e vengono rimosse per sempre sia questa cartella sia quella più vecchia, `AMS2Career`.

Se sei qui da prima del cambio di nome, `AMS2Career` nello stesso posto è quella vecchia casa. Al primo avvio dopo l'aggiornamento l'app rinomina l'intera cartella in `ZeroToApex`, e lo fa solo finché una cartella `ZeroToApex` non esiste ancora: non ne fonde due e non ne sovrascrive una. Se il cambio di nome non può avvenire, il mod continua a leggere `AMS2Career` dov'è, quindi la tua carriera si carica comunque. Due cartelle affiancate vogliono dire che il cambio di nome non è mai avvenuto: il mod sta usando `ZeroToApex`, e qualsiasi cosa tu voglia ancora da `AMS2Career` devi spostarla tu.

## Se qualcosa sembra sbagliato

- **"Ho aperto l'app e la mia carriera è sparita"** - guarda quale slot risulta **Active** nella finestra Play: potrebbe essere selezionato un altro. Se nessuno slot mostra la tua carriera, cerca la sua cartella in `saves\profiles\`. Un salvataggio mancante per il mod non è un errore: si limita a iniziare una carriera nuova.
- **"La procedura di benvenuto è tornata dopo un aggiornamento"** - l'app non è riuscita a leggere `config.json`, quindi te lo richiede. Le tue carriere sono intatte in `saves\`. Completa la procedura e scegli il tuo slot.
- **"C'è un career.sav.tmp nella cartella della mia carriera"** - l'ultimo salvataggio non è riuscito a sostituire il file precedente. Quello precedente è integro, e il colpevole abituale è un antivirus o una sincronizzazione cloud che tiene la cartella aperta. Escludi `%LOCALAPPDATA%\ZeroToApex` da entrambi.
- **"Ho cancellato lo slot sbagliato"** - non c'è più. Solo una copia fatta da te lo riporta indietro.
- **"Ci sono due cartelle e una ha il nome storpiato"** - i nomi utente di Windows con accenti producevano una seconda cartella con l'accento rovinato. Il mod la riunisce a quella giusta all'avvio, e la fusione non sovrascrive mai un file che esiste già dalla parte corretta.
- **"L'angolo dice REP ma quel numero di quattro cifre non è la mia reputazione"** - è il tuo Rating. L'etichetta è sbagliata e verrà corretta. I punti reputazione stanno in **Market**, sotto **REPUTATION**.
- **"Un'impostazione che ho cambiato compare anche nell'altra carriera"** - lingua, percorsi, pannello del visore, **Most cars on track** e la tua risposta su **Send race data** sono condivisi da tutte e tre. Solo difficoltà, meteo e regola delle bandiere gialle appartengono a una singola carriera.
- **"C'è ancora una cartella AMS2Career accanto a ZeroToApex"** - il cambio di nome dalla vecchia non è mai avvenuto, perché la cartella nuova esisteva già. Non è stato fuso niente e non si è perso niente. Il mod legge `ZeroToApex`; sposta a mano quello che ti serve ancora, con l'app chiusa.
- **"L'app è aperta ma non viene salvato niente"** - la carriera viene scritta solo mentre AMS2 è agganciato. Controlla lo stato del collegamento nella schermata Play: **Not connected to the game** vuol dire che non si sta registrando niente.

## Vedi anche

- [Installazione](IT-Installing)
- [Aggiornare e disinstallare](IT-Updating-And-Uninstalling)
- [Settings](IT-Settings)
- [Creare il tuo pilota](IT-Creating-Your-Driver)
- [Glossario](IT-Glossary)
- [Segnalare un problema](IT-Reporting-A-Bug)
- [Risoluzione dei problemi](IT-Troubleshooting)

---

[English](Where-Your-Save-Lives) · [Español](ES-Where-Your-Save-Lives) · [Português](PT-Where-Your-Save-Lives) · **Italiano** · [Deutsch](DE-Where-Your-Save-Lives) · [Français](FR-Where-Your-Save-Lives) · [Русский](RU-Where-Your-Save-Lives) · [한국어](KO-Where-Your-Save-Lives)

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
