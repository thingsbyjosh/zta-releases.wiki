# Versioni e aggiornamenti

Cosa vuol dire il numero di versione nell'angolo, come arriva sul tuo PC uno più recente, e cosa tocca quando arriva.

## Due numeri di versione che non c'entrano niente l'uno con l'altro

**Zero to Apex** ha il suo, e si legge come `0.8.3`. La schermata **Gioca** lo stampa nell'angolo in basso a sinistra con una `v` davanti, e **Impostazioni** → **Aggiornamenti** stampa la stessa cosa come **Current version:**. È quello il numero che serve a una segnalazione.

Anche **Automobilista 2** ne ha uno, ed è del gioco. Ogni versione del mod viene verificata contro build precise del gioco, e l'app le nomina quando serve: premi **Gioca** su una build che non è in quell'elenco e ti ritrovi l'avviso ambra **Versione di AMS2 non supportata**, con la versione letta dal tuo gioco e quelle supportate da questa build. Quel pannello non sta dicendo che la tua installazione del mod è rotta: di solito il gioco si è aggiornato e il mod non è ancora arrivato. [Requisiti e compatibilità](IT-Requirements-And-Compatibility) spiega cosa farci.

## Passare alla 0.8.3

**Questa versione funziona solo con AMS2 V1.7.0.** Sulle versioni più vecchie del gioco l'app si ferma con **Versione di AMS2 non supportata**. Se resti sul ramo `previousbuild` di Steam, tieni Zero to Apex 0.8.2.

1. **Fai una copia dei salvataggi prima di installare**: `%LocalAppData%\ZeroToApex\saves`.
2. Aggiorna Automobilista 2 alla 1.7.0 e installa Zero to Apex 0.8.3. Le tue carriere della 0.8.2 si aggiornano da sole quando le apri. **Non riaprirle con la 0.8.2**: non conosce le nuove classi di AMS2 1.7.0.
3. Vai in **Impostazioni** → **Asset di gioco** → **Rigenera**. Senza, le foto delle nuove auto e dei nuovi circuiti non compaiono. Un avviso nella Home e in **Impostazioni** te lo ricorda.
4. Se sei un sostenitore su Patreon, esci dall'app e ricollegati per aggiornare il tuo livello.

## Come ti arriva una nuova versione

L'app lo chiede da sola, una volta, ogni volta che la apri, e la risposta si vede in due posti.

La schermata **Gioca** la stampa sulla riga in basso a sinistra, subito dopo la versione: **Sei già aggiornato**, oppure **Version 0.8.3 available**, oppure il motivo per cui il controllo non è riuscito.

Se c'è qualcosa di più recente compare anche un pannello intitolato **Aggiornamento disponibile** sopra a quello che stavi guardando, con il numero di versione, un riassunto di cosa è cambiato, **Installa ora** e **Più tardi**. **Più tardi** lo mette via fino alla prossima volta che apri l'app, quindi torna: non è un no definitivo. Il pannello non compare mai sopra a una gara che hai già avviato, e mai sopra alla schermata **Versione di AMS2 non supportata**, che ha un suo pulsante **Cerca un aggiornamento della mod**, il quale diventa **Installa ora** quando ne trova uno.

Puoi anche chiederlo in qualsiasi momento da **Impostazioni** → **Aggiornamenti** → **Cerca aggiornamenti**. In ogni caso la risposta è una riga.

| Riga | Cosa sta succedendo |
|---|---|
| **Verifica…** | Sta chiedendo. Nel frattempo il pulsante è disattivato. |
| **Sei già aggiornato** | Non è pubblicato niente di più recente. |
| **Version 0.8.3 available** | C'è. Il pulsante diventa **Installa ora**. |
| **Downloading… 47%** | Hai premuto **Installa ora**. La percentuale è lo scaricamento. |
| **Riavvio per applicare l'aggiornamento…** | Lo scaricamento è finito e l'app si sta chiudendo per tornare sulla versione nuova. |
| **Update error:** con un motivo | Il controllo o lo scaricamento non è riuscito. |

**Installa ora** fa tutto il lavoro: scarica, installa, riavvia l'app al posto tuo. Gli aggiornamenti arrivano solo dalla pagina ufficiale delle release, e l'app installa solo una release che porta la firma del mod.

Un controllo fallito non ti costa niente e non installa niente: resti sulla versione che avevi. Anche all'avvio è silenzioso: senza connessione semplicemente non compare nessun pannello, e il motivo salta fuori sulla riga della schermata **Gioca** e in **Impostazioni** → **Aggiornamenti**. Premi di nuovo **Cerca aggiornamenti** più tardi, oppure scarica la release a mano.

Chiudi Automobilista 2 prima di installare. L'aggiornamento lascia in pace il gioco e non lo chiude al posto tuo, ma l'app si riavvia per finire, e un gioco già avviato tiene la build con cui è partito. L'app lo mette proprio in questi termini quando provi ad agganciarti a un gioco già aperto: *AMS2 è già aperto. Windows legge il file dell'overlay solo quando il gioco parte, quindi va riavviato. Ogni gara in corso andrà persa.*

## Leggere cosa è cambiato prima di installare

Quando c'è un aggiornamento in attesa, sotto la riga della versione compare un blocco **Novità**, sia nel pannello all'avvio sia in **Impostazioni** → **Aggiornamenti**, con lo stesso testo nei due posti.

È un titolo per ogni cambiamento, con il loro numero indicato accanto come **N changes**, raggruppati sotto le intestazioni usate dalle note di rilascio: **Fixed**, **Added** e così via. Quelle intestazioni restano in inglese anche con l'app impostata in spagnolo, perché sono copiate pari pari dalle note. Quando l'elenco è lungo scorre da solo.

**Mostra il dettaglio** apre il paragrafo dietro a ogni titolo, e **Solo titoli** lo richiude. La guida all'installazione che la pagina delle release aggiunge in fondo non è un cambiamento e non viene contata come tale.

Quando le note di una release non sono scritte in quella forma, non viene disegnato nessun elenco e il pannello è solo il numero di versione e i pulsanti. Non c'è niente che non vada: non c'è niente da riassumere.

## Cosa fa un aggiornamento alla tua carriera

Le tue carriere stanno in `%LOCALAPPDATA%\ZeroToApex\saves`, e installare una versione non tocca quella cartella. Una carriera scritta da una build più vecchia viene portata al passo mentre si carica, nello stesso slot. Alcuni aggiornamenti cambiano il salvataggio per sempre: una carriera aperta in 0.8.3 non va riaperta con la 0.8.2, quindi copia `saves` altrove prima di aggiornare. Nella 0.8.3 le serie F1 1989, 1990 e 1991 seguono le nuove classi del gioco, e le tue auto, l'auto scelta, le statistiche e la difficoltà restano sulla stessa serie e livrea. [Dove vive il tuo salvataggio](IT-Where-Your-Save-Lives) ha il dettaglio della cartella.

Quello che un aggiornamento sostituisce sono anche i dati del mod: calendari, serie, la scala delle categorie, l'elenco delle livree consigliate. Arrivano al primo avvio dell'app dopo l'installazione.

## Quando è il gioco ad aggiornarsi, e non il mod

Ci sono due cose che conviene fare.

Le auto e le piste nuove arrivano senza immagini finché non usi **Impostazioni** → **Asset di gioco** → **Rigenera**, che spiega da sé cosa farà: *rigenera dopo un aggiornamento di AMS2 per prendere le auto e le piste nuove. Le immagini esistenti vengono mantenute; vengono create solo quelle mancanti.*

E se il mod non supporta ancora la build nuova, a **Gioca** ti accoglie l'avviso ambra **Versione di AMS2 non supportata**. **Cerca un aggiornamento della mod** è la prima cosa da provare; **Continua comunque (a tuo rischio)** è la seconda, e vuol dire proprio quello che dice.

## Se qualcosa non torna

- **«Il pannello dell'aggiornamento è tornato dopo che avevo premuto Più tardi»** - **Più tardi** lo nasconde solo per quella sessione. Torna la volta dopo che apri l'app, e continua a tornare finché non installi.
- **«Ho premuto Installa ora e l'app è sparita»** - è **Riavvio per applicare l'aggiornamento…** che fa il suo lavoro. Dalle un momento e torna sulla versione nuova.
- **«Update error e non è stato installato niente»** - non è stato cambiato niente e sei ancora sulla versione che avevi. Riprova; se continua a fallire, installa a mano la release dalla pagina ufficiale.
- **«L'app non mi ha mai parlato di un aggiornamento e ce n'è uno nuovo»** - il controllo all'avvio è silenzioso quando fallisce, e senza connessione l'effetto è identico. Apri **Impostazioni** → **Aggiornamenti** e premi **Cerca aggiornamenti** per vedere il motivo.
- **«Settings dice che sono aggiornato ma vedo una release più recente»** - l'app propone solo quello che la pagina ufficiale delle release indica come l'ultima. Ricontrolla più tardi, e installa quella release a mano se la cosa non cambia.
- **«Il pannello dell'aggiornamento non mostra nessun elenco di modifiche»** - le note di quella release non sono nella forma che il riassunto sa leggere. Il pannello è tutto lì, numero di versione e pulsanti, e l'installazione funziona normalmente.
- **«Ho aggiornato e un calendario, una serie o la scala sembrano ancora quelli vecchi»** - i dati nuovi arrivano al primo avvio dell'app dopo l'installazione. Chiudi del tutto l'app, riaprila, poi riavvia AMS2 perché il gioco rilegga le griglie.
- **«Ho aggiornato e la mia carriera è sparita»** - nessun aggiornamento tocca `saves`. Controlla quale slot dice **Attivo** nella schermata **Gioca**: potrebbe esserne selezionato un altro.
- **«Il pannello ambra dice che la mia versione di AMS2 non è supportata»** - il gioco si è aggiornato prima del mod. Prima **Cerca un aggiornamento della mod**, e solo dopo **Continua comunque (a tuo rischio)**.
- **«Le auto nuove dell'ultimo aggiornamento di AMS2 non hanno foto»** - **Impostazioni** → **Asset di gioco** → **Rigenera**. Tiene le immagini che hai e crea solo quelle mancanti.
- **«Su quale versione sono?»** - in basso a sinistra nella schermata **Gioca**, oppure **Impostazioni** → **Aggiornamenti**. Stampano tutti e due lo stesso numero, ed è quello da indicare.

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

_Zero to Apex 0.8.3 - page reviewed 2026-12-22._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
