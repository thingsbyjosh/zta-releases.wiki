# Aggiornare e disinstallare

Come si aggiorna l'app, che cosa scrive nella tua cartella di Automobilista 2 e come riavere indietro ognuno di quei file.

## Aggiornare alla 0.8.3

Fai prima una copia di `%LocalAppData%\ZeroToApex\saves`. Questa versione funziona solo con AMS2 V1.7.0; se resti sul ramo `previousbuild` di Steam, tieni la 0.8.2. Dopo l'installazione vai in **Impostazioni** → **Asset di gioco** → **Rigenera**, e non riaprire con la 0.8.2 una carriera aggiornata. [Versioni e aggiornamenti](IT-Versions-And-Updates) ha i passaggi.

## Aggiornare l'app

L'app cerca una nuova versione a ogni apertura. Se ce n'è una, compare un pannello intitolato **Aggiornamento disponibile** con il numero di versione, un elenco **Novità** e due pulsanti.

**Novità** è un titolo per ogni modifica, con accanto il numero di modifiche. **Mostra il dettaglio** apre il paragrafo sotto ogni titolo e **Solo titoli** li richiude. Quando le note di una release non sono scritte in quella forma, il blocco semplicemente non viene disegnato, e il resto del pannello funziona come sempre.

**Più tardi** mette via il pannello fino alla prossima apertura dell'app. Non compare mai sopra una gara che hai già lanciato.

Puoi anche andartelo a cercare. **Impostazioni** → **Aggiornamenti** mostra la **Current version** e un pulsante **Cerca aggiornamenti**, e risponde con **Sei già aggiornato**, sei aggiornato, oppure con la versione disponibile, seguita dallo stesso blocco **Novità** e da un pulsante **Installa ora**. La schermata con il pulsante **Gioca** stampa la versione installata in basso a sinistra, con accanto la stessa riga di stato.

**Installa ora** scarica la release mostrando **Download…** con una percentuale, poi dice **Riavvio per applicare l'aggiornamento…** e riavvia l'app per te. Se qualcosa fallisce, la riga dice **Update error** con il motivo e non viene installato niente. Il pannello all'avvio ti lascia allora solo **Più tardi**; **Impostazioni** → **Aggiornamenti** riporta il suo pulsante su **Cerca aggiornamenti**, ed è da lì che riprovi. L'app prende gli aggiornamenti solo dalle release ufficiali, ed è quello che dice la riga sotto quel titolo.

Chiudi Automobilista 2 prima di installarne uno. L'aggiornamento non chiude il gioco al posto tuo e non tocca i tuoi file IA, ma l'app si riavvia per finire, e un gioco già in esecuzione si tiene la build con cui è partito. L'app lo dice a modo suo quando provi ad agganciarti a un gioco già aperto: *Windows only reads the overlay file when the game starts, so it has to be restarted.*

## Che cosa fa un aggiornamento alla tua carriera

Carriere, profili, impostazioni e registri vivono in `%LOCALAPPDATA%\ZeroToApex`, e installare una versione non tocca quella cartella. Una carriera aperta in una versione più nuova viene aggiornata, e tornare a una più vecchia non è supportato. Un salvataggio scritto da una build più vecchia si apre dopo l'aggiornamento con la difficoltà per categoria, la modalità meteo, l'impostazione delle bandiere gialle, la scelta sulla telemetria e i contratti così com'erano. Se la tua carriera veniva da una versione che teneva i file sotto il vecchio nome di cartella, l'app la trova lo stesso. Una carriera rimasta sparsa fuori dalla cartella dei salvataggi viene archiviata dentro al successivo avvio, classifiche di stagione e di campionato comprese, e non sovrascrive mai una più recente che sia già lì.

Quello che un aggiornamento cambia davvero sono i dati del mod: calendari, serie e l'elenco delle livree consigliate. L'app controlla quei dati a ogni avvio e copia dentro la versione nuova quando è cambiata, quindi arrivano al primo avvio dopo l'installazione — cioè al riavvio che fa da sé l'aggiornatore.

## Dopo un aggiornamento di Automobilista 2

Quando è il gioco ad aggiornarsi, ci sono due cose che vale la pena fare.

Le auto e i circuiti nuovi hanno bisogno delle loro immagini. **Impostazioni** → **Asset di gioco** → **Rigenera**, che ti dice che cosa farà: *Rigenera dopo un aggiornamento di AMS2 per includere nuove auto e nuovi circuiti. Le immagini esistenti restano; si creano solo quelle mancanti.*

Se il mod non si è ancora messo in pari con il gioco, ti trovi davanti la schermata **Versione di AMS2 non supportata**, che nomina la versione che hai e quelle supportate da questa build, e offre **Cerca un aggiornamento della mod** e **Continua comunque (a tuo rischio)**. Prendi la prima prima della seconda.

## Che cosa scrive il mod nella tua cartella di gioco

Tre cose, e tornano indietro in tre modi diversi.

| Che cosa | Dove | Chi lo riprende |
|---|---|---|
| Le griglie IA delle classi che corri | `UserData\CustomAIDrivers` | l'app quando la chiudi, **Ripristina originali** e il disinstallatore |
| `dinput8.dll`, il file attraverso cui il gioco carica il mod | accanto all'eseguibile del gioco | l'app quando la chiudi, e il disinstallatore |
| I pacchetti di livree installati da **Skins** | `Vehicles\Textures\CustomLiveries\Overrides` | nessuno |

Prima di scrivere una griglia, il mod mette da parte il tuo file per quella classe e lo conserva. Un file che non ha mai sovrascritto non è suo da toccare, e resta dov'è.

`dinput8.dll` viene rimosso quando chiudi l'app, Alt+F4 compreso, e ripulito al successivo avvio se l'app è stata terminata invece che chiusa. Windows non cancella un file che il gioco tiene aperto, quindi se Automobilista 2 è ancora in esecuzione l'app aspetta che esca prima di rimuoverlo; se il gioco sopravvive all'attesa, ci pensa il successivo avvio dell'app. Se avevi già un `dinput8.dll` tuo, viene spostato di lato con lo stesso nome più `.ztobak` in coda, e rimesso a posto quando la copia del mod se ne va.

## Riavere i propri file IA originali

Il pulsante sta nella schermata con **Gioca**, in basso a sinistra, sulla stessa riga della versione: **Ripristina originali**. Diventa **Conferma ripristino** e **Annulla**, due clic, perché sovrascrive dei file. Passandoci sopra il puntatore compare la regola per intero: *La mod di carriera scrive le sue griglie IA in UserData\CustomAIDrivers, salvando prima qualsiasi file che avevi già. Questo ripristina i tuoi originali e rimuove i file della mod. Chiudi prima AMS2; la mod riscriverà le sue griglie la prossima volta che giochi.*

Automobilista 2 deve essere chiuso. Con il gioco in esecuzione ricevi **Chiudi prima Automobilista 2 — i suoi file sono in uso mentre il gioco è in esecuzione.** e non viene toccato niente. Se l'app non riesce a capire se il gioco è in esecuzione, si rifiuta allo stesso modo e mostra invece l'errore in cui è incappata: chiuso è l'unico stato in cui accetta di agire. Il pulsante è anche grigio mentre l'app sta avviando il gioco o si sta ancora collegando, quindi lascia che quella schermata si assesti.

Quando funziona risponde **Fatto — {n} file tuoi ripristinati, {n} file della mod rimossi.** Sono due conteggi diversi. Ripristinati vuol dire i tuoi file rimessi a posto. Rimossi vuol dire le griglie del mod nelle classi in cui non avevi mai avuto un file tuo. Se il primo numero è più basso di quanto ti aspettavi, è così che deve essere: restituisce solo quello che aveva preso.

Il ripristino regge fino al lancio successivo. Premere **Gioca** riscrive le griglie del mod prima che il gioco parta, quindi i rivali con nome tornano e i tuoi file vanno di nuovo da parte. Se vuoi quella cartella lasciata in pace per sempre, disinstalla, oppure smetti di avviare il gioco dall'app.

Se preferisci andare a vedere di persona, le copie di sicurezza stanno in quella stessa cartella, accanto ai file da cui vengono: il tuo originale tiene il suo nome con `.careerbak` in coda. Cercare quella parola dentro la cartella tira fuori ogni file che il mod ha messo da parte. Rimetterne a posto uno a mano vuol dire chiudere il gioco, cancellare la versione del mod e togliere il suffisso — il pulsante fa esattamente questo, per tutti in una volta.

Il pulsante tocca quell'unica cartella e nient'altro. `dinput8.dll` non ne fa parte, e se ne va quando chiudi l'app.

Entrambi i conteggi finiscono nel registro, in **Impostazioni** → **Supporto** → **Vedi registro**, così puoi verificare a posteriori che sia stato eseguito.

**Nessuna configurazione trovata — completa prima la procedura guidata iniziale.** vuol dire che l'app non sa dov'è installato Automobilista 2. Completa la procedura di benvenuto, che è quella con cui l'app si apre quando non ha configurazione, e riprova.

## Disinstallare

Disinstalla **Zero to Apex** da Windows come qualsiasi altra cosa.

La sua pagina di conferma porta una casella tutta sua, **Delete the application data**, cancella i dati dell'applicazione, e parte non spuntata.

- Non spuntata, `%LOCALAPPDATA%\ZeroToApex` resta dov'è con le tue carriere, i profili, le impostazioni e i registri. Reinstalla l'app più avanti e li riprende esattamente da lì.
- Spuntata, quella cartella viene cancellata, carriere comprese. L'app non ne tiene copia da nessun'altra parte. Nel dubbio, copiala prima altrove.

Poi ripulisce la cartella di gioco, e mentre lo fa ti parla:

1. Se Automobilista 2 è aperto: *Automobilista 2 is running and must be closed to restore your AI files and remove dinput8.dll from the game folder. Anything you have on track will be lost. Click OK to close it, or Cancel to stop the uninstall.* — il gioco è in esecuzione e va chiuso per ripristinare i file IA e togliere `dinput8.dll` dalla cartella di gioco, quello che hai in pista andrà perso, OK per chiuderlo o Cancel per fermare la disinstallazione. Cancel ferma la disinstallazione senza cambiare niente.
2. Se la chiusura non ha attecchito: *Could not confirm Automobilista 2 was closed. If it is still running, the next step may offer a retry.* — non è stato possibile confermare la chiusura, e se il gioco è ancora in esecuzione il passo successivo potrebbe offrire un nuovo tentativo.
3. Ripristina i file IA esattamente come fa il pulsante, e ritira `dinput8.dll` dalla cartella di gioco.
4. Se quel file è ancora bloccato: *dinput8.dll may still be in use, or the restore step failed to run. Close Automobilista 2 and retry, or cancel and remove it by hand later.* — potrebbe essere ancora in uso o il ripristino potrebbe non essere partito; chiudi il gioco e riprova, oppure annulla e toglilo a mano più tardi. Riprova quando il gioco se n'è davvero andato.
5. Se è andato storto qualcos'altro: *Cleanup finished with warnings (code N). If Automobilista 2 misbehaves, check for a leftover dinput8.dll in the game folder.* — pulizia finita con avvisi, e se AMS2 si comporta male cerca un `dinput8.dll` rimasto nella cartella di gioco. La disinstallazione finisce comunque. Quel numero vale la pena citarlo in una segnalazione.

I tuoi dati vengono cancellati per ultimi, dopo quella pulizia. Annulla a uno dei primi due messaggi e la disinstallazione si ferma lì, senza cambiare niente e senza toccare le tue carriere. Annulla al messaggio sul file bloccato e la disinstallazione tira dritto fino in fondo: il file resta nella cartella di gioco perché tu lo cancelli a mano, e una **Delete the application data** spuntata si prende comunque i tuoi dati.

## Che cosa lascia dietro la disinstallazione

Le tue livree. La scheda **Skins** installa i pacchetti dentro Automobilista 2, una cartella per auto sotto `Vehicles\Textures\CustomLiveries\Overrides`, e quello è contenuto del gioco, non del mod: il gioco legge quelle livree che questo mod sia installato o no, le livree prese altrove vivono nello stesso posto, e svuotare quella cartella porterebbe via il lavoro di altre persone. Perciò il disinstallatore non la apre mai. Per liberarti di una livrea, chiudi il gioco, cancella la cartella dell'auto che non vuoi più e riavvia AMS2.

La tua impostazione video. Se hai lasciato che la procedura di benvenuto mettesse il gioco in finestra senza bordi con **Correggilo per me**, quella modifica è finita nella configurazione video del gioco, e la disinstallazione non la annulla. Una copia del file com'era prima della modifica sta lì accanto. Imposta la modalità di finestra che vuoi dalle impostazioni video del gioco.

I tuoi file IA, che è tutto il senso del passo di ripristino. Dopo una disinstallazione quella cartella contiene quello che ci hai messo tu e nient'altro.

## Ricominciare da zero

A volte, davanti a un guasto che sopravvive a tutto il resto, la risposta è rimettere il mod com'era il primo giorno. L'ordine conta, e dentro c'è una trappola.

1. **Copia prima le tue carriere.** `%LOCALAPPDATA%\ZeroToApex\saves\profiles` è la cartella che le contiene. Copiala da un'altra parte — il desktop va benissimo. Da qui in avanti niente in questo elenco chiede conferma prima di cancellare.
2. **Disinstalla da Windows**, non cancellando cartelle. È il disinstallatore a ripristinare i tuoi file IA e a ritirare `dinput8.dll` dalla cartella di gioco, e cancellare a mano salta tutti e due i passaggi. Rispondi ai suoi messaggi; la sezione qui sopra li passa in rassegna uno per uno.
3. **Poi cancella le due cartelle rimaste.** Qui sta la trappola: sono due, nello stesso posto, e i loro nomi si distinguono solo per gli spazi.

   | Cartella | Che cosa contiene |
   |---|---|
   | `%LOCALAPPDATA%\Zero to Apex` | L'applicazione in sé, dove l'ha messa l'installatore |
   | `%LOCALAPPDATA%\ZeroToApex` | Le tue carriere, le impostazioni, i registri e i dati scaricati |

   Cancella anche una cartella che sia lì da prima del cambio di nome, se ne trovi una: `%LOCALAPPDATA%\AMS2Career`. Le carriere ne sono state spostate fuori automaticamente, quindi ormai non contiene niente che ti serva.
4. **Installa di nuovo**, e indica alla procedura di benvenuto dov'è il tuo gioco, come hai fatto la prima volta.
5. **Riporta indietro le tue carriere** con l'**Importa save esistente** della procedura, che importa un salvataggio esistente, oppure rimettendo al suo posto la cartella che hai copiato al punto 1.

Ci sono due cose che una reinstallazione pulita non tocca, perché nessuna delle due appartiene al mod: le livree che hai installato dentro Automobilista 2 e l'impostazione video senza bordi, se hai lasciato che la procedura la cambiasse. Sono trattate tutte e due qui sopra, in che cosa lascia dietro la disinstallazione.

## Se qualcosa sembra sbagliato

- **"Ho disinstallato e le skin del mod sono ancora nel gioco"** - sono livree che hai installato dentro Automobilista 2, non file del mod, e il disinstallatore lascia in pace la cartella delle livree del gioco di proposito. Chiudi il gioco e cancella le cartelle delle auto che non vuoi più sotto `Vehicles\Textures\CustomLiveries\Overrides`.
- **"Restore originals mi dice di chiudere AMS2 e il gioco è chiuso"** - un processo rimasto in giro conta comunque. Cerca AMS2AVX.exe in Gestione attività e riprova. Se il messaggio è un errore sconosciuto invece di quella riga, è il controllo stesso ad essere fallito e non è stato toccato niente, il che è voluto.
- **"Ho ripristinato i miei file e i piloti del mod sono di nuovo in griglia"** - **Gioca** riscrive le griglie prima di ogni avvio. Il ripristino dura fino a quel momento.
- **"Il ripristino ha rimesso meno file di quanti ce ne sono nella cartella"** - restituisce solo i file che aveva messo da parte. Gli altri non erano mai stati sovrascritti.
- **"Ho disinstallato e il gioco si comporta ancora come se il mod ci fosse"** - un `dinput8.dll` rimasto nella cartella di gioco, che è esattamente quello che indica l'avviso di pulizia. Cancellalo a gioco chiuso. Se ne avevi uno tuo, la sua copia è lì accanto con `.ztobak` in coda; togli quel suffisso per rimetterlo al suo posto.
- **"Ho aggiornato e un calendario o una serie sembrano ancora quelli vecchi"** - i dati nuovi arrivano al primo avvio dell'app dopo l'aggiornamento. Chiudi del tutto l'app, riaprila e poi riavvia AMS2 perché rilegga le griglie.
- **"Il pannello dell'aggiornamento continua a tornare"** - **Più tardi** lo nasconde solo per quella sessione, non per sempre.
- **"Ho spuntato Delete the application data e rivoglio la mia carriera"** - nessuno ne ha tenuto copia. Se hai un `career.sav` di prima, l'**Importa save esistente** della procedura di benvenuto lo riporta dentro.

## Vedi anche

- [Installazione](IT-Installing)
- [Dove vive il tuo salvataggio](IT-Where-Your-Save-Lives)
- [Requisiti e compatibilità](IT-Requirements-And-Compatibility)
- [Livree e pacchetti di skin](IT-Skins-And-Liveries)
- [Rivali e griglie](IT-Rivals-And-Grids)
- [Versioni e aggiornamenti](IT-Versions-And-Updates)
- [Risoluzione dei problemi](IT-Troubleshooting)

---

[English](Updating-And-Uninstalling) · [Español](ES-Updating-And-Uninstalling) · [Português](PT-Updating-And-Uninstalling) · **Italiano** · [Deutsch](DE-Updating-And-Uninstalling) · [Français](FR-Updating-And-Uninstalling) · [Русский](RU-Updating-And-Uninstalling) · [한국어](KO-Updating-And-Uninstalling)

_Zero to Apex 0.8.3 - page reviewed 2026-12-22._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
