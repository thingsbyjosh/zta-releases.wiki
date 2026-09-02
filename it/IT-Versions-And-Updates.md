# Versioni e aggiornamenti

Cosa vuol dire il numero di versione nell'angolo, come arriva sul tuo PC uno più recente, e cosa tocca quando arriva.

## Due numeri di versione che non c'entrano niente l'uno con l'altro

**Zero to Apex** ha il suo, e si legge come `0.6.5`. La schermata **Play** (quella da cui parte il gioco) lo stampa nell'angolo in basso a sinistra con una `v` davanti, e **Settings** (le impostazioni) → **Updates** stampa la stessa cosa come **Current version:**. È quello il numero che serve a una segnalazione.

Anche **Automobilista 2** ne ha uno, ed è del gioco. Ogni versione del mod viene verificata contro build precise del gioco, e l'app le nomina quando serve: premi **Play** su una build che non è in quell'elenco e ti ritrovi l'avviso ambra **AMS2 version not supported**, con la versione letta dal tuo gioco e quelle supportate da questa build. Quel pannello non sta dicendo che la tua installazione del mod è rotta: di solito il gioco si è aggiornato e il mod non è ancora arrivato. [Requisiti e compatibilità](IT-Requirements-And-Compatibility) spiega cosa farci.

## Come ti arriva una nuova versione

L'app lo chiede da sola, una volta, ogni volta che la apri, e la risposta si vede in due posti.

La schermata **Play** la stampa sulla riga in basso a sinistra, subito dopo la versione: **You are up to date** (sei aggiornato), oppure **Version 0.6.5 available** (è disponibile una nuova versione), oppure il motivo per cui il controllo non è riuscito.

Se c'è qualcosa di più recente compare anche un pannello intitolato **Update available** sopra a quello che stavi guardando, con il numero di versione, un riassunto di cosa è cambiato, **Install now** e **Later**. **Later** lo mette via fino alla prossima volta che apri l'app, quindi torna: non è un no definitivo. Il pannello non compare mai sopra a una gara che hai già avviato, e mai sopra alla schermata **AMS2 version not supported**, che ha un suo pulsante **Check for a mod update**, il quale diventa **Install now** quando ne trova uno.

Puoi anche chiederlo in qualsiasi momento da **Settings** → **Updates** → **Check for updates**. In ogni caso la risposta è una riga.

| Riga | Cosa sta succedendo |
|---|---|
| **Checking…** | Sta chiedendo. Nel frattempo il pulsante è disattivato. |
| **You are up to date** | Non è pubblicato niente di più recente. |
| **Version 0.6.5 available** | C'è. Il pulsante diventa **Install now**. |
| **Downloading… 47%** | Hai premuto **Install now**. La percentuale è lo scaricamento. |
| **Restarting to apply the update…** | Lo scaricamento è finito e l'app si sta chiudendo per tornare sulla versione nuova. |
| **Update error:** con un motivo | Il controllo o lo scaricamento non è riuscito. |

**Install now** fa tutto il lavoro: scarica, installa, riavvia l'app al posto tuo. Gli aggiornamenti arrivano solo dalla pagina ufficiale delle release, e l'app installa solo una release che porta la firma del mod.

Un controllo fallito non ti costa niente e non installa niente: resti sulla versione che avevi. Anche all'avvio è silenzioso: senza connessione semplicemente non compare nessun pannello, e il motivo salta fuori sulla riga della schermata **Play** e in **Settings** → **Updates**. Premi di nuovo **Check for updates** più tardi, oppure scarica la release a mano.

Chiudi Automobilista 2 prima di installare. L'aggiornamento lascia in pace il gioco e non lo chiude al posto tuo, ma l'app si riavvia per finire, e un gioco già avviato tiene la build con cui è partito. L'app lo mette proprio in questi termini quando provi ad agganciarti a un gioco già aperto: *AMS2 è già aperto. Windows legge il file dell'overlay solo quando il gioco parte, quindi va riavviato. Ogni gara in corso andrà persa.*

## Leggere cosa è cambiato prima di installare

Quando c'è un aggiornamento in attesa, sotto la riga della versione compare un blocco **What's new**, sia nel pannello all'avvio sia in **Settings** → **Updates**, con lo stesso testo nei due posti.

È un titolo per ogni cambiamento, con il loro numero indicato accanto come **N changes**, raggruppati sotto le intestazioni usate dalle note di rilascio: **Fixed**, **Added** e così via. Quelle intestazioni restano in inglese anche con l'app impostata in spagnolo, perché sono copiate pari pari dalle note. Quando l'elenco è lungo scorre da solo.

**Show the detail** apre il paragrafo dietro a ogni titolo, e **Headlines only** lo richiude. La guida all'installazione che la pagina delle release aggiunge in fondo non è un cambiamento e non viene contata come tale.

Quando le note di una release non sono scritte in quella forma, non viene disegnato nessun elenco e il pannello è solo il numero di versione e i pulsanti. Non c'è niente che non vada: non c'è niente da riassumere.

## Cosa fa un aggiornamento alla tua carriera

Niente. Le tue carriere stanno in `%LOCALAPPDATA%\ZeroToApex\saves`, e installare una versione non tocca quella cartella. Una carriera scritta da una versione più vecchia viene portata al passo mentre si carica, mantenendo la sua difficoltà per categoria, la sua modalità meteo, la sua impostazione delle bandiere gialle e i suoi contratti, e resta nello stesso slot con gli stessi soldi, le stesse classifiche e lo stesso registro delle gare. Disinstallare è l'unica cosa che può rimuovere una carriera, e solo se spunti la casella che lo dice. [Dove vive il tuo salvataggio](IT-Where-Your-Save-Lives) ha il dettaglio della cartella, e copiare `saves\profiles\` da un'altra parte è la copia di sicurezza, se ne vuoi una comunque.

Quello che un aggiornamento sostituisce sono i dati del mod: calendari, serie, la scala delle categorie, l'elenco delle livree consigliate. Arrivano al primo avvio dell'app dopo l'installazione, cioè al riavvio che l'aggiornamento fa già per te, quindi quando torni a guardare l'app è già successo. Riavvia anche Automobilista 2 prima della gara successiva, perché il gioco legge le griglie una volta sola, quando parte.

## Quando è il gioco ad aggiornarsi, e non il mod

Ci sono due cose che conviene fare.

Le auto e le piste nuove arrivano senza immagini finché non usi **Settings** → **Game assets** → **Regenerate**, che spiega da sé cosa farà: *rigenera dopo un aggiornamento di AMS2 per prendere le auto e le piste nuove. Le immagini esistenti vengono mantenute; vengono create solo quelle mancanti.*

E se il mod non supporta ancora la build nuova, a **Play** ti accoglie l'avviso ambra **AMS2 version not supported**. **Check for a mod update** è la prima cosa da provare; **Continue anyway (at your own risk)** è la seconda, e vuol dire proprio quello che dice.

## Etichette che questa versione sbaglia

Alcune cose sullo schermo sono notoriamente sbagliate e aspettano una versione futura. Sono scritte qui perché tu non passi una serata a decidere se l'errore è tuo.

L'etichetta **REP** in alto a destra, sotto il tuo nome, mostra un numero di quattro cifre. **Quel numero è il tuo Rating, non i tuoi punti reputazione.** L'etichetta è nel posto sbagliato e verrà corretta. Fino ad allora leggi quell'angolo come il tuo Rating: il tuo livello sportivo, quello con cui si misurano i sedili e la tua posizione nel mondo. I punti reputazione sono il numero di due o tre cifre in **Market** (il mercato piloti), sotto l'intestazione **REPUTATION**. Dopo una gara, **Results** (i risultati) li mostra uno accanto all'altro, una scheda **ELO** e una scheda **REP**, ed è il modo più rapido per vedere che sono due numeri distinti. [Glossario](IT-Glossary) spiega cosa muove ciascuno.

[Limiti noti](IT-Known-Limitations) contiene il resto di quello che questa versione ancora non fa.

## Se qualcosa non torna

- **«Il pannello dell'aggiornamento è tornato dopo che avevo premuto Later»** - **Later** lo nasconde solo per quella sessione. Torna la volta dopo che apri l'app, e continua a tornare finché non installi.
- **«Ho premuto Install now e l'app è sparita»** - è **Restarting to apply the update…** che fa il suo lavoro. Dalle un momento e torna sulla versione nuova.
- **«Update error e non è stato installato niente»** - non è stato cambiato niente e sei ancora sulla versione che avevi. Riprova; se continua a fallire, installa a mano la release dalla pagina ufficiale.
- **«L'app non mi ha mai parlato di un aggiornamento e ce n'è uno nuovo»** - il controllo all'avvio è silenzioso quando fallisce, e senza connessione l'effetto è identico. Apri **Settings** → **Updates** e premi **Check for updates** per vedere il motivo.
- **«Settings dice che sono aggiornato ma vedo una release più recente»** - l'app propone solo quello che la pagina ufficiale delle release indica come l'ultima. Ricontrolla più tardi, e installa quella release a mano se la cosa non cambia.
- **«Il pannello dell'aggiornamento non mostra nessun elenco di modifiche»** - le note di quella release non sono nella forma che il riassunto sa leggere. Il pannello è tutto lì, numero di versione e pulsanti, e l'installazione funziona normalmente.
- **«Ho aggiornato e un calendario, una serie o la scala sembrano ancora quelli vecchi»** - i dati nuovi arrivano al primo avvio dell'app dopo l'installazione. Chiudi del tutto l'app, riaprila, poi riavvia AMS2 perché il gioco rilegga le griglie.
- **«Ho aggiornato e la mia carriera è sparita»** - nessun aggiornamento tocca `saves`. Controlla quale slot dice **Active** nella schermata **Play**: potrebbe esserne selezionato un altro.
- **«Il pannello ambra dice che la mia versione di AMS2 non è supportata»** - il gioco si è aggiornato prima del mod. Prima **Check for a mod update**, e solo dopo **Continue anyway (at your own risk)**.
- **«Le auto nuove dell'ultimo aggiornamento di AMS2 non hanno foto»** - **Settings** → **Game assets** → **Regenerate**. Tiene le immagini che hai e crea solo quelle mancanti.
- **«L'angolo dice REP ma quel numero sembra il mio ELO»** - è il tuo Rating. L'etichetta è sbagliata e verrà corretta. I punti reputazione stanno in **Market**, sotto **REPUTATION**.
- **«Su quale versione sono?»** - in basso a sinistra nella schermata **Play**, oppure **Settings** → **Updates**. Stampano tutti e due lo stesso numero, ed è quello da indicare.

## Vedi anche

- [Aggiornare e disinstallare](IT-Updating-And-Uninstalling)
- [Requisiti e compatibilità](IT-Requirements-And-Compatibility)
- [Dove vive il tuo salvataggio](IT-Where-Your-Save-Lives)
- [Settings](IT-Settings)
- [Limiti noti](IT-Known-Limitations)
- [Segnalare un problema](IT-Reporting-A-Bug)
- [Glossario](IT-Glossary)

---

[English](Versions-And-Updates) · [Español](ES-Versions-And-Updates) · [Português](PT-Versions-And-Updates) · **Italiano** · [Deutsch](DE-Versions-And-Updates) · [Français](FR-Versions-And-Updates) · [Русский](RU-Versions-And-Updates) · [한국어](KO-Versions-And-Updates)

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
