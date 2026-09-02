# Installazione

Zero to Apex si installa come qualsiasi altro programma per Windows, e la prima volta che lo apri una procedura guidata in cinque passi trova il gioco, controlla un'impostazione e prepara le immagini.

## Prima di scaricare

Avvia Automobilista 2 una volta e lascia che arrivi ai menu. Il passo 2 della procedura cerca la cartella utente del gioco basandosi sul file di configurazione video che il gioco scrive al primo avvio, quindi su una macchina dove il gioco non è mai partito non c'è niente da trovare.

Controlla anche lo spazio libero. Il passo 4 genera le foto delle auto e le mappe dei circuiti dalla tua copia del gioco: mentre lavora gli servono circa 10 GB di spazio temporaneo, e a fine lavoro ne restano occupati circa 450 MB. Lo spazio temporaneo deve essere libero sul disco che Windows usa per i file temporanei, che di solito è il disco di Windows anche quando il gioco sta da tutt'altra parte.

## Procurarsi l'installer

Prendi l'installer dalla pagina ufficiale delle release su GitHub e da nessun'altra parte. Ogni release carica un file `SHA256SUMS.txt` accanto all'installer, così puoi verificare il file prima di eseguirlo. In PowerShell, `Get-FileHash <l'installer> -Algorithm SHA256` stampa l'hash di quello che hai; se corrisponde a quello pubblicato, hai scaricato i byte pubblicati. È questo che dimostra un hash. Da solo non dimostra che un file sia sicuro.

Eseguilo, poi apri **Zero to Apex** dal menu Start.

## Avvisi di Windows e antivirus

Il download è firmato. Un'autorità di certificazione ha verificato l'identità che c'è dietro, quindi la richiesta di installazione mostra un editore invece di dire sconosciuto. Quello che mostra è il nome legale dello sviluppatore, non il marchio: quel tipo di certificato viene rilasciato a una persona, quindi "Zero to Apex" non è il nome che leggerai lì.

Puoi comunque incontrare la schermata blu **Windows protected your PC** per i primi download di una versione nuova. Quella schermata conta quante persone hanno già eseguito quel file preciso, non che cosa c'è dentro, e nessun certificato di nessun tipo la salta. Clicca su **More info** e poi su **Run anyway**.

Alcuni antivirus vanno oltre e agiscono direttamente sui file. Due cose dell'app invitano a farlo. I suoi file sono nuovi di zecca a ogni release e non li ha ancora eseguiti quasi nessuno, il che basta da solo a un motore che assegna punteggi in base alla reputazione. E per entrare dentro il gioco l'app mette un file chiamato `dinput8.dll` nella cartella di Automobilista 2, cioè una cartella di mod che scrive dentro una cartella di gioco. Nessuna delle due cose è un verdetto sul contenuto. E i verdetti cambiano anche da soli, senza che nessuno tocchi il codice, quindi una versione che risultava pulita può essere segnalata un mese dopo da un motore e da nessun altro. Se il tuo protesta, mandaci il testo esatto e il nome del motore che l'ha detto.

Se qualcosa viene bloccato o sparisce, procedi in quest'ordine:

1. Apri **Protection History** in Sicurezza di Windows e leggi che cosa è stato preso e con che nome.
2. Confronta lo SHA-256 dell'installer con l'elenco pubblicato insieme a quella release.
3. Se non corrisponde, cancellalo e riscarica dalla pagina ufficiale delle release.
4. Se corrisponde e sei convinto che il blocco sia sbagliato, segnalalo al tuo fornitore di antivirus come falso positivo. È così che si risolve per tutti, non solo per te.

Ripristina quello che è già in quarantena prima di avviare l'app. Un file messo in quarantena e poi rimesso a posto solo in parte è la causa abituale dell'errore sullo strumento di estrazione danneggiato al passo 4.

Se dopo tutto questo decidi di creare un'eccezione, tre cartelle coprono i file che l'app scrive: la cartella in cui l'hai installata, `%LOCALAPPDATA%\ZeroToApex`, dove vivono la tua carriera, le impostazioni e i registri, e la cartella di gioco di Automobilista 2, dove sta quel file di caricamento mentre giochi, insieme ai file delle griglie IA che scrive il mod e alle livree che installi dall'app. Escludi quelle cartelle, non un disco intero, e mai al posto di aver prima verificato l'hash.

## I cinque passi

L'intestazione li conta, da **Step 1 of 5** a **Step 5 of 5**, con i puntini accanto. **Continue**, in basso a destra, resta grigio finché il passo su cui sei non è soddisfatto, e **Back** ti riporta al precedente.

**1. Language.** English o Español. Tutta l'app cambia nel momento in cui premi, procedura guidata compresa. In seguito la cambi con il pulsante **EN** / **ES** nella barra in alto, non da **Settings**.

**2. Finding Automobilista 2.** Due righe, **Game installation** e **Game user folder**. Ognuna mostra a sinistra il percorso trovato e a destra un indicatore di stato; un **Found** verde su entrambe e qui hai finito. Il rilevamento cerca Steam stesso solo nelle sue due posizioni standard sotto Programmi, sul disco C:; il gioco poi può stare su qualsiasi disco, perché da lì l'app segue l'elenco delle tue librerie Steam. È un client Steam installato in un posto insolito a far tornare la ricerca a mani vuote. Quando una riga dice **Not found**, premi **Choose folder…** e indicala tu. La procedura controlla quello che hai scelto e ti avverte se è la cartella sbagliata: **Couldn't find AMS2AVX.exe there.** per l'installazione, e **Couldn't find graphicsconfigdx11.xml there. Run the game once, then retry.** per la cartella utente, che è il messaggio che ottieni quando il gioco non è mai stato avviato. **Continue** resta spento finché entrambe le righe non sono verdi.

**3. Display requirement.** Qui l'app si spiega da sola: **The app covers the game window in management mode, so AMS2 must run in borderless.** — in modalità gestione l'app copre la finestra del gioco, quindi AMS2 deve girare in finestra senza bordi. Se sei già a posto, ricevi **Borderless is enabled.** e puoi andare avanti. Altrimenti ricevi **AMS2 is not in borderless mode.** e due pulsanti. **Fix it for me** cambia l'impostazione per te, tenendo prima una copia della tua configurazione video originale. **Re-check** rilegge l'impostazione, ed è quello che premi dopo averla cambiata dentro il gioco. Il gioco deve essere chiuso perché l'app possa toccare quel file, e mentre è aperto ricevi **Close AMS2 first so I can edit the display config.** e il pulsante di correzione resta disattivato. **Continue** non si accende finché l'app non legge la finestra senza bordi, e non c'è modo di saltare questo passo.

**4. Prepare game assets.** Premi **Generate now** e parte, con una barra di avanzamento e una riga che dice che cosa sta estraendo e convertendo, e sotto un pulsante **Cancel**. Ci mette all'incirca dai tre ai sei minuti. Le immagini sono ricavate dalla tua installazione; niente del gioco viene ridistribuito. Puoi saltare del tutto il passo premendo **Continue**, e in quel caso l'app lavora con immagini segnaposto e le vere le generi più tardi da **Settings**, sotto **Game assets**, con **Regenerate** — quella scheda compare solo quando l'app è agganciata al gioco. Quello che non puoi fare è andare avanti mentre la generazione è in corso.

**5. Your career.** Tre card, e la card è il pulsante: in questo passo non c'è nessun **Continue**. L'unica che fa davvero qualcosa è **Import existing save**. Apre un selettore di cartelle per portarti dietro una carriera da una versione più vecchia: scegli la cartella che contiene il `career.sav`, non quella sopra, e l'app copia quel file nella propria cartella sotto `%LOCALAPPDATA%\ZeroToApex`. Se nella cartella scelta non c'è nessun salvataggio, la procedura te lo dice subito — anche se per ora stampa un codice breve, non una frase. Se il salvataggio viene da una versione che il motore non riesce più a leggere, lo scopri dopo, quando prova a caricarlo. **New career** e **Just explore** chiudono semplicemente la procedura e ti lasciano sulla stessa schermata, che è dove la carriera viene poi creata davvero.

Tutto quello che hai scelto viene scritto in `%LOCALAPPDATA%\ZeroToApex`. La procedura guidata non ricompare, a meno che quella configurazione sparisca, torni illeggibile o non contenga più un percorso al tuo gioco.

## Quando il passo 4 fallisce

Gli errori compaiono in rosso sotto il passo, e l'app sostituisce il dettaglio tecnico grezzo con qualcosa su cui puoi agire. Tre li riconosce per nome.

| Che cosa dice | Che cosa fare |
|---|---|
| **The extraction tool needs the .NET Runtime for 64-bit Windows, and it is not installed on this PC.** | Installa il .NET Runtime, assicurandoti di prendere la versione x64. Il messaggio contiene il collegamento alla pagina di download. |
| **Not enough temporary disk space (~10 GB needed during generation).** | Libera spazio sul disco che Windows usa per i file temporanei, che non è per forza il disco su cui hai installato. |
| Un messaggio che dice che lo strumento di estrazione incluso nell'app è danneggiato e non può partire | Un'installazione interrotta, oppure un antivirus che ne ha messo in quarantena un pezzo. Il messaggio finisce con che cosa fare: **Reinstall the app — and if your antivirus flags it, allow the install folder — then try again.** |

Tutto il resto compare come **Generation failed:** seguito dal motivo di fondo. Copia quella riga rossa prima di lasciare il passo: la procedura te la mostra, ma non la registra da nessuna parte. La stessa operazione lanciata più tardi da **Settings** la riporta invece come **Failed:**, e quella finisce nell'**Activity log** — **Settings**, **Support**, **View log** apre la cartella con i file da allegare a una segnalazione.

**Retry** rilancia tutto il passo. Farlo più volte non fa danni: le immagini già esistenti vengono tenute e si creano solo quelle mancanti. I file temporanei vengono ripuliti a ogni uscita, anche quando annulli.

## Che cosa vedi dopo

Finire la procedura guidata non ti butta dentro una carriera. Ti lascia sulla schermata di avvio, che dice **Not connected to the game**, non collegato al gioco, e non mostra nessuna scheda, perché niente della carriera funziona finché l'app e Automobilista 2 non sono agganciati.

Le tue carriere vivono qui, sotto **Driver profile**, in tre slot. Uno slot vuoto dice **+ NEW CAREER**; premilo e lo slot diventa la scelta del **Career pace**, il ritmo della carriera, e scegliendo **Easy**, **Normal** o **Hard** la carriera viene creata. Quella scelta è fissa per quel salvataggio: scala i soldi, i REP e gli XP che guadagni, e non tocca l'IA in pista. Finché non selezioni uno slot, **Play** resta grigio e la riga sotto dice **Pick a career, or create one, to start**, scegli una carriera o creane una per iniziare.

**Play** è l'unica via d'ingresso. Mette il file del mod nella cartella di gioco e poi avvia AMS2 tramite Steam. Un gioco che hai avviato tu da Steam è Automobilista 2 e basta, e l'app si offrirà di riavviarlo.

Una volta agganciato, quando l'app mostra le sue schede, guarda l'angolo in alto a destra. Mostra il tuo nome e, sotto, l'etichetta **REP** seguita da un numero di quattro cifre. **Quel numero è il tuo Rating, non i tuoi punti reputazione.** L'etichetta è nel posto sbagliato e verrà corretta; fino ad allora, leggi quell'angolo come il tuo Rating. I punti reputazione sono il numero molto più piccolo in **Market**, sotto **REPUTATION**.

## Se qualcosa sembra sbagliato

- **"La procedura guidata è tornata dopo che avevo già sistemato tutto"** - l'app la salta solo quando il suo file di configurazione si rilegge senza problemi, quindi un `%LOCALAPPDATA%\ZeroToApex` mancante o danneggiato te la rifà fare. Il tuo salvataggio è un file a parte e non si perde per questo.
- **"Il passo 2 non trova il gioco e io ce l'ho di sicuro"** - il rilevamento cerca solo nelle due posizioni standard di Steam. Usa **Choose folder…** e indica la cartella che contiene il gioco.
- **"La riga della cartella utente resta rossa"** - quella riga cerca un file che il gioco scrive al primo avvio. Lancia Automobilista 2, arriva ai menu, chiudilo e poi premi di nuovo **Choose folder…**.
- **"Fix it for me non fa niente"** - il pulsante è disattivato mentre il gioco è in esecuzione, con sotto **Close AMS2 first so I can edit the display config.** Chiudi il gioco e premi **Re-check**.
- **"Il passo di importazione mi ha mostrato un codice breve invece di una frase"** - vuol dire che nella cartella che hai scelto non c'è nessun `career.sav`. Scegli la cartella che contiene il file, non quella sopra.
- **"La generazione delle immagini si è fermata quasi subito"** - leggi la riga rossa invece di riprovare alla cieca. Runtime mancante, spazio temporaneo assente e strumento di estrazione danneggiato lo dicono ciascuno a modo suo, e ciascuno vuole una soluzione diversa.
- **"Ho installato tutto, ma le auto sembrano tutte uguali"** - hai saltato o annullato il passo 4, quindi sei sui segnaposto. **Settings**, **Game assets**, **Regenerate**.
- **"L'antivirus ha cancellato qualcosa durante l'installazione"** - ripristinalo prima dalla quarantena, poi verifica lo SHA-256 dell'installer contro l'elenco della release prima di installare di nuovo.
- **"Il mio antivirus lo chiama virus. È sicuro?"** - controlla prima l'hash contro `SHA256SUMS.txt`: quello ti dice che nessuno ha sostituito il file lungo la strada. Poi segnala il rilevamento al tuo fornitore come falso positivo, e manda a noi il testo e il nome del motore. Solo dopo vale la pena fare un'eccezione, e solo per le tre cartelle elencate sopra.

## Vedi anche

- [Requisiti e compatibilità](IT-Requirements-And-Compatibility)
- [Agganciarsi ad AMS2](IT-Linking-With-AMS2)
- [Impostazioni obbligatorie di AMS2](IT-Required-AMS2-Settings)
- [Creare il tuo pilota](IT-Creating-Your-Driver)
- [Dove vive il tuo salvataggio](IT-Where-Your-Save-Lives)
- [Aggiornare e disinstallare](IT-Updating-And-Uninstalling)
- [Settings](IT-Settings)
- [Risoluzione dei problemi](IT-Troubleshooting)
- [Segnalare un problema](IT-Reporting-A-Bug)
- [Glossario](IT-Glossary)

---

[English](Installing) · [Español](ES-Installing) · [Português](PT-Installing) · **Italiano** · [Deutsch](DE-Installing) · [Français](FR-Installing) · [Русский](RU-Installing) · [한국어](KO-Installing)

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
