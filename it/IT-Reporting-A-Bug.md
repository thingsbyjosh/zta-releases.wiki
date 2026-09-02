# Segnalare un problema

Una segnalazione che porta a una correzione ha quattro parti: cosa ti aspettavi, cosa è successo invece, più o meno quando è successo, e i due file di log che il mod tiene esattamente per questo.

## Le quattro parti

Tre puoi scriverle solo tu. Nel log non ci sono.

1. **Cosa ti aspettavi.** «Mi aspettavo di poter firmare l'offerta.»
2. **Cosa è successo invece.** «Il pulsante non faceva niente.»
3. **Quando, e ogni quanto.** L'ora dell'orologio fa trovare la tua riga in pochi secondi. Se succede ogni volta o è successo una volta sola decide come viene inseguito.
4. **I log.** Allegati come file, non come schermate di file.

Poi il contesto che restringe il campo: quale carriera, la tua versione da **Settings** (le impostazioni) → **Updates** → **Current version:**, e se AMS2 era aperto o eri nell'app da sola. Se riguarda una gara, indica serie, appuntamento, classe e pista. Se riguarda un sedile, indica la squadra.

La cosa più utile che puoi fare prima di mandare qualsiasi cosa è riprodurre il problema una volta, in modo pulito: riavvia l'app, fai la sequenza più corta che lo provoca, fermati, copia i log. Un file che copre un tentativo vale più di un file che copre un'intera serata.

## I due file

**Settings** → **Support** contiene una scheda, **Activity log** (il registro delle attività): *un unico file con tutto quello che è successo: gare, acquisti, cambi di difficoltà, azioni dell'app. Se qualcosa va storto, condividi questo file insieme alla tua segnalazione.* Il pulsante **View log** accanto apre `%LOCALAPPDATA%\ZeroToApex\logs` in Esplora risorse.

Lì dentro stanno due file, e li vuoi tutti e due.

| File | Che cos'è |
|---|---|
| `zta_support.log` | La tua sessione scritta a frasi: cosa hai aperto, cosa ha fatto il mod, cosa non è riuscito e perché. Questo leggilo tu prima di scrivere qualsiasi cosa. |
| `zta_engine.log` | Il dettaglio da dentro AMS2. Molto più lungo e molto più tecnico. Allegalo lo stesso, perché un crash è spiegato qui e in nessun altro posto. |

Sono tutti e due testo semplice, e tutti e due marcano ogni riga con data e ora fino al millesimo di secondo. È così che una riga dell'uno si abbina a una riga dell'altro, e al momento che ricordi.

Nessuno dei due cresce all'infinito. Quando uno diventa molto grande il mod lo ricomincia da capo al prossimo avvio e scrive una riga per dire che l'ha fatto, quindi copiali fuori poco dopo il problema e non tre sessioni più tardi.

## Cosa c'è già dentro, così non devi scriverlo tu

- La versione dell'app e la lingua dell'interfaccia, sulla prima riga della sessione.
- Ogni cartella che l'app è andata a cercare all'avvio, ciascuna segnata come trovata o mancante.
- Ogni schermata che hai aperto, in ordine, e per offerte, trattative ed eventi l'identificativo di quella che stavi guardando.
- Ogni azione mandata dall'app al gioco e cosa è tornato indietro, rifiuti compresi, con il motivo scritto per esteso. Un ordine che al gioco non è proprio arrivato viene registrato esattamente così.
- Ogni gara: la tua posizione d'arrivo, quanti erano in pista, serie, classe e pista, e il tuo giro migliore.
- Se ogni valore della preparazione della gara è arrivato nel gioco, oppure quali non ci sono arrivati.
- Ogni movimento di denaro, con la sua causa.
- I cambi di difficoltà, una riga per categoria, compresi la misura della gara di taratura e ogni gara che il mod ha deciso di non conteggiare.
- Foto di auto, mappe di piste e immagini dei pacchetti che non si sono caricate, con il percorso esatto che ha fallito.
- Salvataggi che non si sono potuti scrivere, e se il salvataggio precedente è sopravvissuto.
- I crash dell'interfaccia. La schermata **Something went wrong** scrive l'errore nel log *prima* di comparire, quindi è già registrato quando premi **Restart the app**.

Su quest'ultimo punto c'è un tetto. Dopo una serie di errori dell'interfaccia in una singola sessione il log smette di registrarli e scrive una riga per dire che ha smesso, e gli errori identici di fila vengono uniti in uno solo. Esistono tutti e due perché una schermata rotta non seppellisca tutto il resto, e sono tutti e due un motivo per riavviare e riprodurre il problema una volta invece di continuare a giocare per un'ora.

## Leggi prima il log: certi problemi dicono da soli come si risolvono

È scritto per essere letto da te, non solo da noi.

Quando AMS2 butta via la nostra griglia e ti ritrovi a correre contro piloti generici, il log lo dice, elenca i piloti che non ha riconosciuto e dà la soluzione: rimuovi o disattiva il pacchetto di livree, oppure rigenera le griglie da **Settings** e riavvia AMS2. Quando una pista usa una variante aerodinamica di una classe che il mod non copre ancora, il log dice che il pacchetto di livree *non* c'entra e ti chiede di segnalare il nome della classe, che stampa. Quando un altro programma sta avvolgendo il renderer del gioco e il pannello dentro al gioco non riesce a disegnarsi, nomina quel programma e l'impostazione da spegnere. Quando la preparazione della gara non si è potuta applicare in tempo, dice quali parti sono rimaste come le aveva il gioco. Quando la memoria condivisa tace durante una gara, ti dice che la gara non può essere conteggiata e ti indirizza a **Options** → **System** → **Shared Memory** = **"Project CARS 2"** in AMS2.

Dove una riga porta la soluzione, magari non hai proprio bisogno di segnalare niente. Dove non la porta, incollare la riga vale più che descriverla.

## Dopo che AMS2 si chiude da solo

Avvia l'app e ricollegati. Il log di supporto apre la nuova sessione con una riga che dice che la sessione di gioco precedente è finita con un crash, e nomina il componente che ha fatto cadere il gioco. Di solito quella singola riga è tutta la segnalazione.

Accanto ai log può comparire anche un file chiamato `zta_crash_<data>_<ora>.dmp`. È un'istantanea del gioco nel momento in cui è morto, e ne vengono tenuti solo i tre più recenti perché non ti riempiano il disco. È un file grosso, quindi mandalo solo se ti viene chiesto. La riga di log è quella che si legge per prima.

## Cose già note

Segnalare di nuovo queste ti costa tempo e a noi non dice niente di nuovo.

**Il numero REP in alto a destra.** Sotto il tuo nome l'app mostra l'etichetta **REP** seguita da un numero di quattro cifre. Quel numero è il tuo Rating, non i tuoi punti reputazione. Sono due cose diverse: il Rating è il tuo livello sportivo ed è sempre di quattro cifre, mentre i punti reputazione partono da zero e restano piccoli a lungo. L'etichetta è nel posto sbagliato e verrà corretta. Fino ad allora leggi quell'angolo come il tuo Rating, e leggi i punti reputazione in **Market** (il mercato piloti), sotto **REPUTATION**. [Glossario](IT-Glossary) spiega qual è quale e dove viene mostrato ciascuno.

**Safe mode: this AMS2 build is not supported; game actions are disabled.** e l'avviso **AMS2 version not supported** sono il mod che si rifiuta di girare contro una versione di AMS2 su cui non è stato verificato. È una protezione, non un guasto. Quello che vale la pena dirci è su quale versione di AMS2 sei.

**Requires DLC** su una serie, e un appuntamento legato a un circuito che non possiedi, sono contenuti che non hai e non un difetto. Il log nomina il pacchetto.

[Limiti noti](IT-Known-Limitations) contiene il resto dell'elenco.

## Dove mandarla

**Join the Discord** è il pulsante in fondo alla colonna di destra in **Hub** (la schermata iniziale), e sulla finestra Play prima che il gioco sia collegato. Si apre nel tuo browser abituale.

Condividere i dati delle gare è un'altra cosa. **Settings** → **Send race data** manda classe, pista, impostazioni di avvio, risultato e tempi sul giro di ogni gara perché si possa tarare la difficoltà dell'IA, e non porta mai né un log né un messaggio. Attivarlo non segnala niente, e disattivarlo non ti impedisce di segnalare.

## Se qualcosa non torna

- **«View log ha aperto una cartella vuota»** - l'app crea la cartella che ci sia stato scritto qualcosa o no. Se c'è `zta_support.log` e non c'è `zta_engine.log`, il mod non si è mai caricato dentro AMS2. È quella la cosa da segnalare, e il primo file la spiega.
- **«L'app non si apre proprio, quindi non c'è nessun log»** - la cartella contiene comunque l'ultima sessione che è girata. Le sue ultime righe sono la miglior prova che esiste. Mandale, precisando che quella è l'esecuzione precedente a quella fallita.
- **«Il log si interrompe a metà sessione»** - smette di registrare gli errori dell'interfaccia dopo una serie di essi, e scrive una riga per dirlo. Riavvia, riproduci una volta, manda quel file più corto.
- **«C'è dentro tutta la serata e non so cosa conta»** - vai per orario. Ogni riga ne porta uno, fino al millesimo di secondo.
- **«Il file è troppo grande da allegare»** - comprimilo in zip, oppure ritaglialo ai minuti attorno al problema, precisando che l'hai ritagliato.
- **«Non voglio che i percorsi delle mie cartelle finiscano pubblicati»** - le righe di avvio elencano i percorsi che l'app ha controllato, e quelli contengono il tuo nome utente di Windows. C'è dentro anche il nome del tuo pilota. Cancellali prima di pubblicare. Del tuo PC non viene registrato nient'altro.
- **«Non trovo il numero di versione»** - **Settings** → **Updates**, la riga **Current version:**.
- **«Ho avuto Something went wrong e ho riavviato prima di copiare qualcosa»** - l'errore era stato scritto prima che la schermata comparisse, e riavviare non cancella il file. È ancora lì.
- **«La mia gara non è stata conteggiata e voglio segnalarlo»** - cerca prima la riga sulla memoria condivisa. Se c'è, la soluzione è nelle opzioni di AMS2, e quella gara è comunque persa.

## Vedi anche

- [Risoluzione dei problemi](IT-Troubleshooting)
- [Limiti noti](IT-Known-Limitations)
- [Dove vive il tuo salvataggio](IT-Where-Your-Save-Lives)
- [Settings](IT-Settings)
- [Glossario](IT-Glossary)
- [Versioni e aggiornamenti](IT-Versions-And-Updates)
- [Risoluzione dei problemi in VR](IT-VR-Troubleshooting)

---

[English](Reporting-A-Bug) · [Español](ES-Reporting-A-Bug) · [Português](PT-Reporting-A-Bug) · **Italiano** · [Deutsch](DE-Reporting-A-Bug) · [Français](FR-Reporting-A-Bug) · [Русский](RU-Reporting-A-Bug) · [한국어](KO-Reporting-A-Bug)

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
