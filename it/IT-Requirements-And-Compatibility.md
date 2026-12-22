# Requisiti e compatibilità

Che cosa serve a Zero to Apex sul tuo PC, contro quali versioni di Automobilista 2 è validato e che cosa fa quando la tua configurazione non è una di quelle che conosce.

## Che cosa ti serve

| | |
|---|---|
| Windows 10 o 11, a 64 bit | L'app è un programma per Windows. Non esiste una versione per Linux o macOS. |
| Automobilista 2 comprato e installato tramite Steam | Il pulsante **Gioca** avvia il gioco attraverso Steam, quindi Steam deve essere installato e in grado di lanciare AMS2. |
| Il gioco avviato almeno una volta | AMS2 crea la sua cartella utente solo al primo avvio, ed è lì che l'app legge le tue impostazioni di visualizzazione. |
| Circa 10 GB liberi sul disco che Windows usa per i file temporanei, e circa 450 MB che restano occupati dopo | Al primo avvio l'app genera le foto delle auto e le mappe dei circuiti dalla tua installazione. I 10 GB sono temporanei e vengono liberati da soli quando il passo finisce. |
| Il .NET Runtime per Windows a 64 bit | Serve solo per quel passo delle immagini. Senza, ricevi un messaggio con l'indirizzo della pagina di download, e puoi saltare il passo e giocare con le immagini segnaposto. |

Su Steam il tuo gioco deve essere su AMS2 1.7.0 (vedi sotto). Anche due impostazioni dentro AMS2 devono essere a posto: **Shared Memory** su **Project CARS 2**, e la finestra senza bordi. [Impostazioni obbligatorie di AMS2](IT-Required-AMS2-Settings) le spiega entrambe; la seconda te la controlla la procedura guidata al primo avvio.

Tutto quello che fa il mod è in singolo giocatore. Scrive la tua gara nel **Custom Race** del gioco e ne rilegge il risultato; con le lobby online non ha niente a che vedere.

Non ti serve un account. **Collega Patreon**, in **Impostazioni**, riguarda solo le funzioni per i sostenitori. E non ti servono tutti i DLC: le serie il cui contenuto non possiedi mostrano **Richiede DLC** e restano chiuse, e il resto della carriera va avanti lo stesso.

## Trovare il gioco

Il passo 2 della procedura guidata, **Ricerca di Automobilista 2**, mostra due righe: **Installazione del gioco**, l'installazione del gioco, e **Cartella utente del gioco**. Ognuna finisce con un **Trovato** verde o un **Non trovato** rosso, con accanto **Scegli cartella…** per indicarla a mano. **Continua** resta spento finché non sono verdi entrambe.

La ricerca conosce solo le due cartelle standard di Steam su C:. Dove si trova il *gioco* non conta: una libreria Steam su un secondo disco viene trovata senza problemi, perché l'app legge l'elenco delle tue librerie e lo segue. Quello che non viene trovato in automatico è un client Steam che hai spostato altrove — allora **Installazione del gioco** esce **Non trovato** e sei tu a indicare la cartella. Le due righe sono indipendenti: la cartella utente viene cercata nei Documenti, quindi può essere verde mentre l'installazione è rossa.

Quando una riga esce **Non trovato** al giro automatico, la scritta sotto dice che cosa stava cercando: **Non ho trovato AMS2AVX.exe lì.** per l'installazione, e **Non ho trovato graphicsconfigdx11.xml lì. Avvia il gioco una volta, poi riprova.** per la cartella utente, cioè avvia una volta il gioco e riprova. Il secondo caso è quasi sempre un gioco installato ma mai aperto. Se poi scegli a mano una cartella sbagliata, la riga mostra il percorso che hai indicato e resta rossa.

## Il tuo schermo

AMS2 deve girare in finestra senza bordi. La procedura guidata spiega il perché al passo **Requisito schermo**: **L'app copre la finestra del gioco in modalità gestione, quindi AMS2 deve girare in borderless.** Legge la tua impostazione e mostra **Borderless è attivo.** oppure **AMS2 non è in modalità borderless.**, e **Continua** si accende solo quando legge la prima.

**Correggilo per me** applica la modifica al posto tuo e tiene una copia della configurazione video originale accanto all'originale. Vuole il gioco chiuso: con AMS2 aperto ricevi **Chiudi prima AMS2, così posso modificare la config dello schermo.**, chiudi prima AMS2, e il pulsante resta disattivato. Se preferisci cambiarla dentro AMS2, fallo lì e poi premi **Ricontrolla**.

È questo passo a bloccare di solito le postazioni a tre schermi, perché quelle configurazioni restano spesso in una modalità a schermo intero e il passo non diventa verde finché non legge la finestra senza bordi.

Per il resto, risoluzione e proporzioni sono libere. Tripli schermi, ultrawide e formati insoliti sono gestiti: quando il mod attraversa i menu del gioco per preparare la tua gara, misura la fascia in cui il gioco disegna davvero il menu invece di dare per scontato che riempia lo schermo, così un desktop molto largo in cui AMS2 centra il menu con due bande nere funziona come un normale monitor 16:9.

L'app in sé è una finestra come un'altra su uno dei tuoi schermi. Si ricorda dove l'hai messa — posizione, dimensioni, monitor e se era massimizzata — e riapre lì la volta dopo; se quel monitor non è più collegato, riapre su un altro. In modalità gestione va a schermo intero sullo schermo dove si trova, e il pulsante ❐ in alto a destra la riporta a finestra. La scelta resta: l'app ritorna nella modalità che hai scelto per ultima.

## Quali versioni di AMS2 funzionano

Ogni versione del mod è validata contro build precise del gioco. Zero to Apex 0.8.3 richiede **Automobilista 2 V1.7.0**: build 1.7.0.24 e 1.7.0.25. Se resti sul ramo `previousbuild` di Steam, tieni Zero to Apex 0.8.2. L'elenco che conta è quello stampato dentro l'app.

Quando premi **Gioca** su una build che non è in quell'elenco, l'app si ferma prima di avviare qualsiasi cosa e mostra un pannello ambra, **Versione di AMS2 non supportata**, con il nome della versione letta dal tuo gioco e di quelle supportate da questa build. Hai due vie d'uscita. **Cerca un aggiornamento della mod** cerca una versione più recente di Zero to Apex, e diventa **Installa ora** quando ce n'è una. **Continua comunque (a tuo rischio)** gioca lo stesso, e il pannello dice che cosa stai accettando: girare su una build non validata può far crashare il gioco.

Se la versione non è leggibile affatto, non sei bloccato e il gioco parte normalmente.

C'è un secondo caso, più silenzioso: il gioco parte e si aggancia, ma il mod non riesce a inserirsi in quella build. **Hub** mostra allora, in ambra, **Modalità sicura: questa build di AMS2 non è supportata; le azioni di gioco sono disabilitate.** Puoi girare per la carriera, ma niente che tocchi il gioco funzionerà finché il mod non si sarà messo in pari.

## Driver video e overlay

Se un altro programma infila un proprio strato fra AMS2 e lo schermo, il pannello del mod dentro il gioco può ritrovarsi senza un posto dove disegnare: le gare vengono preparate correttamente ma nel gioco non vedi succedere niente.

Il mod si accorge di quell'incapsulamento all'avvio del gioco e scrive nel registro di supporto una riga con il nome del programma responsabile. Quando riconosce NVIDIA Smooth Motion, la riga porta con sé anche la soluzione: NVIDIA App > Graphics > Automobilista 2 > Smooth Motion su off, poi riavvia il gioco. Per tutto il resto ti dice di chiudere gli strumenti di cattura e di overlay, o di disattivare il loro aggancio DirectX su AMS2, e di riavviare il gioco. Il registro si legge da **Impostazioni**, **Supporto**, **Vedi registro**.

## Memoria

Su alcune macchine si crea un blocco lungo quando premi **Gara**, con l'uso di memoria del gioco che sale mentre non succede niente. L'interruttore per quel caso sta in basso a sinistra nella schermata **Gioca**: **Low RAM (sperimentale)**, poca RAM, sperimentale. Il suo suggerimento dichiara lo scambio: evita al mod una pesante ricerca su tutta la memoria mentre la gara carica. Ha effetto dal lancio successivo del gioco.

## Convivere con altri mod

Per entrare dentro il gioco il mod mette un file chiamato `dinput8.dll` nella cartella di AMS2 prima del lancio, e il gioco lo carica all'avvio. Tre conseguenze da conoscere.

Il file viene tolto quando chiudi l'app — se AMS2 è ancora aperto, l'app aspetta un po' che il gioco si chiuda, perché Windows non cancella un file che il gioco ha caricato — e se non è riuscita a toglierlo allora, lo ripulisce al successivo avvio dell'app. Quindi AMS2 avviato direttamente da Steam, con Zero to Apex chiuso, è il tuo gioco normale senza mod.

Se un altro programma aveva messo un suo `dinput8.dll` nella cartella di AMS2 (gli strumenti per volante e force feedback lo fanno), viene spostato di lato, mai sovrascritto, e torna al suo posto quando il nostro viene tolto. Finché il nostro è al suo posto, il mod fa passare tutto attraverso il file di quel programma, che quindi continua a funzionare.

Windows legge quel file solo all'avvio del gioco. È il motivo per cui, se avvii AMS2 per conto tuo e poi apri l'app, ricevi **AMS2 is running but not linked to the app.**, AMS2 è in esecuzione ma non è agganciato all'app, e il pulsante principale diventa **Riavvia AMS2**. Premerlo non chiude ancora niente: si spiega con **AMS2 è già aperto. Windows legge il file dell'overlay solo all'avvio del gioco, quindi va riavviato. Qualsiasi gara in corso andrà persa.** e aspetta una seconda pressione su **Sì, chiudi e riavvia**.

Il resto dell'installazione resta intatto. Il mod scrive le sue griglie IA nella cartella dei piloti IA del gioco, facendo una copia di sicurezza di qualsiasi file già presente. **Ripristina originali** te li restituisce e cancella quello che ha scritto il mod. Sta in basso a sinistra nella schermata **Gioca**, accanto al numero di versione, e vuole due pressioni: la seconda dice **Conferma ripristino**. Funziona solo a gioco chiuso, altrimenti ricevi **Chiudi prima Automobilista 2 — i suoi file sono in uso mentre il gioco è in esecuzione.** Il mod riscrive le sue griglie alla prossima pressione di **Gioca**.

Le livree reali facoltative vengono installate nella cartella `Overrides` del gioco, esattamente dove le mette un'installazione manuale.

## Antivirus

I software di sicurezza a volte si interessano al file di cui sopra, o all'app stessa. Se finisce in quarantena, **Gioca** fallisce con il pannello **Il bridge di AMS2 non si è avviato** e una riga che nomina quello che manca, seguita da tre passi: controllare la cronologia di protezione di Sicurezza di Windows per un Zero to Apex messo in quarantena, reinstallare solo dalla release ufficiale verificandone lo SHA-256 pubblicato, e segnalare il file al proprio fornitore di sicurezza come falso positivo se è stato bloccato. Il passo di generazione delle immagini può essere colpito allo stesso modo, e lo dice: **The extraction tool that ships with the app (PCarsTools.exe) is damaged, so it cannot start.**, lo strumento di estrazione incluso nell'app è danneggiato e non può partire.

## Linux, Proton e Steam Deck

Non supportati. L'unica cosa pubblicata è un installer per Windows, e l'unica configurazione testata è Windows 10 o 11 a 64 bit. Uno Steam Deck gira sullo stesso stack Linux e riceve la stessa risposta.

Proton esegue programmi Windows, quindi la domanda torna sempre. Il punto è che Zero to Apex non gira semplicemente di fianco al gioco. Legge la tua libreria Steam, mette un file nella cartella del gioco, avvia il gioco tramite Steam, si aggancia mentre gira, e legge e scrive la cartella utente del gioco per tutto il tempo. Ognuna di queste cose attraversa il confine fra l'app e il gioco, e dentro un livello di compatibilità i due sono mondi separati finché qualcuno non li fa condividere. Niente nell'app cerca di sistemare quella condivisione, e nessuna sua parte è testata lì. Se riesci a farne funzionare un pezzo, sulle parti che non funzionano non possiamo aiutarti.

## VR

La VR è supportata e ha pagine sue. In breve: la riga nella schermata **Gioca** commuta fra **Schermo** e **VR**, e sotto **VR** la scelta del runtime è fra **SteamVR**, **Oculus VR** e **Scegli in Steam** per tutto quello che passa dal selettore di avvio di Steam. Il pannello fluttuante dentro il visore funziona su SteamVR e su Oculus. OpenComposite (con VDXR, PimaxXR, WMR o l'OpenXR di Meta) viene rilevato da solo, e anche lì il pannello compare nel visore.

## Se qualcosa sembra sbagliato

- **«Dice Not found e il mio gioco è lì, sul disco D:»** - il disco non c'entra. L'app trova qualsiasi libreria Steam; l'unica cosa che cerca solo nel posto standard è il client Steam stesso. Usa **Scegli cartella…** sulla riga **Installazione del gioco** e indicagli la cartella che contiene AMS2AVX.exe o AMS2.exe.
- **"Continue è grigio e non riesco a superare la procedura guidata"** - una delle due righe del passo di rilevamento non è verde, oppure il passo della visualizzazione non ha ancora letto la finestra senza bordi. Entrambe le condizioni stanno sul passo che hai davanti.
- **"Con tre schermi non parte"** - i tripli schermi sono supportati. Controlla prima il passo **Requisito schermo**: quelle postazioni restano spesso in una modalità a schermo intero, e la procedura non va avanti finché non legge **Borderless è attivo.** Poi verifica se la finestra dell'app si è aperta su uno schermo che non stai guardando: riapre dove l'avevi lasciata.
- **"AMS2 non si è avviato in tempo."** - l'app aspetta due minuti che il gioco compaia. Steam che si aggiorna, una ricompilazione degli shader o un disco lento possono sforare. Premi di nuovo **Gioca** quando il gioco è su.
- **«Il pannello ambra dice che la mia versione di AMS2 non è supportata»** - il tuo gioco non è sulla 1.7.0, oppure si è aggiornato prima del mod. Controlla la versione che nomina, poi usa **Cerca un aggiornamento della mod**. **Continua comunque (a tuo rischio)** c'è, se accetti il rischio di crash.
- **"Hub dice Safe mode e niente di legato al gioco funziona"** - il mod è agganciato ma non riesce a inserirsi in quella build di AMS2. Stessa causa, stessa soluzione: aggiorna il mod.
- **"La generazione è fallita e parla di .NET"** - lo strumento che legge i file del gioco ha bisogno del .NET Runtime a 64 bit. Installalo e premi **Riprova**, oppure premi **Continua** e genera le immagini più tardi da **Impostazioni**.
- **"Spazio su disco temporaneo insufficiente (~10 GB necessari durante la generazione)."** - lo spazio serve sul disco su cui Windows tiene i file temporanei, di solito quello dov'è installato Windows, non quello dov'è il gioco.
- **"AMS2 gira ma nel gioco non vedo mai la schermata del mod"** - probabilmente qualcosa sta incapsulando il renderer. Leggi prima il registro di supporto: nomina il programma. NVIDIA Smooth Motion e le sostituzioni della NVIDIA App per Automobilista 2 sono il caso più comune; gli strumenti di cattura e overlay sono l'altro. Spegni il colpevole e riavvia il gioco.
- **"Ho avviato AMS2 da Steam e l'app non si aggancia"** - il gioco legge il file del mod solo all'avvio, quindi va riavviato. Il pulsante offre esattamente questo.

## Vedi anche

- [Installazione](IT-Installing)
- [Agganciarsi ad AMS2](IT-Linking-With-AMS2)
- [Impostazioni obbligatorie di AMS2](IT-Required-AMS2-Settings)
- [Aggiornare e disinstallare](IT-Updating-And-Uninstalling)
- [Giocare in VR](IT-Playing-In-VR)
- [DLC e contenuti mancanti](IT-DLC-And-Missing-Content)
- [Dove vive il tuo salvataggio](IT-Where-Your-Save-Lives)
- [Versioni e aggiornamenti](IT-Versions-And-Updates)
- [Risoluzione dei problemi](IT-Troubleshooting)
- [Limiti noti](IT-Known-Limitations)

---

[English](Requirements-And-Compatibility) · [Español](ES-Requirements-And-Compatibility) · [Português](PT-Requirements-And-Compatibility) · **Italiano** · [Deutsch](DE-Requirements-And-Compatibility) · [Français](FR-Requirements-And-Compatibility) · [Русский](RU-Requirements-And-Compatibility) · [한국어](KO-Requirements-And-Compatibility)

_Zero to Apex 0.8.3 - page reviewed 2026-12-22._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
