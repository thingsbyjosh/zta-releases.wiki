# Limiti noti

Le cose che Zero to Apex non può fare, e quelle che fa in un modo che è meglio sapere adesso invece di scoprire a metà stagione.

## Problemi noti nella 0.8.3

- **Le vetture comprate prima della 0.8.3** si possono ancora rivendere alla vecchia maniera, e lo stesso vale per una vettura comprata con uno sconto del 100 %.
- I **tryout** possono ancora cambiare rating, XP e REP. Non è stato confermato che un tryout non faccia mai punti in un campionato.
- **Risultati non registrati.** Alcuni giocatori segnalano gare che non vengono registrate. L'app ti avvisa quando AMS2 ha un blocco Shared Memory che non viene mai riempito; restano aperte altre cause. Manda il tuo log se ti succede.
- **Inviti che non arrivano.** Alcuni giocatori di alto livello non ne ricevono. In questa versione nessuna regola è cambiata.
- **Il passo dell'IA in qualifica** può sembrare molto più veloce che in gara.
- **Crash all'avvio** segnalato da un giocatore. Nessuna correzione per ora.
- **Iscriverti a un round futuro** può mostrare due date diverse nell'avviso, la data di arrivo e la data della gara.
- **Alcuni piloti F-Classic** (Erik Comas, Mauricio Gugelmin) mancano ancora dall'elenco piloti.
- **Le nuove foto delle auto** non compaiono finché non rigeneri gli asset di gioco (**Impostazioni** → **Asset di gioco** → **Rigenera**).
- **La VR tramite Virtual Desktop e SteamVR può scattare**, con o senza il mod.

## Deve essere l'app ad avviare il gioco. Non si aggira.

Il mod entra in Automobilista 2 attraverso un file che l'app lascia nella tua cartella di gioco prima che il gioco parta, e Windows quel file lo legge una volta sola, all'avvio. Il file sta lì solo mentre l'app è aperta, e viene tolto quando la chiudi.

Quindi AMS2 avviato da Steam, da un collegamento sul desktop o dalla cartella di gioco è AMS2 puro. Nessuna carriera, nessuna delle tue griglie, nessun risultato registrato, nessun modo di agganciarsi dopo. Passa sempre da **Gioca**.

La VR non cambia niente di tutto questo. **Modalità di avvio** con **VR** selezionato, e la riga **Runtime VR** sotto — **SteamVR**, **Oculus VR**, **Scegli in Steam** — decidono solo *come* l'app avvia il gioco. Non ti danno un modo di avviarlo tu ed essere comunque collegato. Se AMS2 è già aperto quando premi **Gioca**, il pulsante diventa **Riavvia AMS2** e ti dice perché prima di chiudere qualsiasi cosa: **AMS2 è già aperto. Windows legge il file dell'overlay solo all'avvio del gioco, quindi va riavviato. Qualsiasi gara in corso andrà persa.**.

Non c'è nessuna impostazione per disattivarlo, e non ci sarà.

## AMS2 legge quello che scriviamo una volta sola, all'avvio

Il gioco carica livree e impostazioni quando parte, quindi la maggior parte delle modifiche fatte mentre AMS2 è in esecuzione arriva in pista al prossimo avvio. Le griglie dei piloti fanno eccezione: l'app le ricarica senza riavvio.

| Cosa è cambiato | Dove lo vedi | Cosa serve |
|---|---|---|
| I piloti hanno cambiato sedile dopo una firma o un cambio di stagione | Niente: l'app ricarica le griglie nel gioco in esecuzione. Solo se non ci riesce, una finestra, **Le griglie in pista non sono aggiornate** | **Riavvia AMS2 ora** in quella finestra, oppure **Ignora** per continuare a correre con le formazioni vecchie. |
| Hai installato una livrea | **Installed — restart AMS2 to see it** | Riavvio |
| Hai cambiato **Max auto in pista** | **Nuovo limite salvato. AMS2 lo legge all'avvio — se il gioco è aperto adesso, riavvialo per correre con questo limite.** | Riavvio |
| Hai cambiato profilo di carriera e le griglie sono state ricostruite | **Le griglie sono state rigenerate per questo profilo. Riavvia AMS2 per applicarle.** | Riavvio |
| È stato pubblicato un nuovo evento speciale | Compare sotto **Eventi speciali** quando riapri l'app | Riavvia il gioco; l'invito arriva nella tua **Posta** al prossimo avvio |

Gli eventi speciali vengono cercati ogni volta che l'app si apre, non a intervalli, quindi è riaprire l'app che li va a prendere. Senza connessione restano quelli che avevi già e non si perde niente.

## Solo modalità senza bordi

AMS2 deve girare in modalità finestra senza bordi, cosa che viene verificata nella procedura guidata al primo avvio, e non esiste una modalità a schermo intero né un interruttore per rinunciare al requisito. Se a schermo intero la tua macchina fa più frame che senza bordi, quella differenza è il prezzo di far girare il mod: l'app copre la finestra del gioco in modalità gestione e restituisce il focus quando premi Race, e nessuna delle due cose funziona contro una finestra che il gioco possiede in esclusiva.

Quello che ci guadagni è che l'app non disegna sopra alla tua gara. Dal momento in cui una gara parte resta ridotta a icona, e torna avanti solo quando sei di nuovo al menu principale di AMS2. **Impostazioni** → **Focus automatico** disattiva quel passaggio di consegne se preferisci muovere le finestre a mano. [Impostazioni obbligatorie di AMS2](IT-Required-AMS2-Settings) ha tutto il ragionamento e il passaggio della procedura guidata.

## Quanto ti costa il mod mentre guidi

Il mod gira dentro ad Automobilista 2, sullo stesso thread che disegna i tuoi fotogrammi, quindi non è gratis. Due cose nell'app cambiano quanto costa, e vale la pena provarle prima di ogni altra:

- **Impostazioni** → **Prestazioni** → **Max auto in pista** riduce le griglie grandi a un numero che scegli tu. **Nessun limite** le lascia stare. Vale dal prossimo avvio del gioco.
- **Low RAM (sperimentale)**, in basso a sinistra nella schermata **Gioca**: *attivalo se AMS2 si blocca a lungo (e la sua RAM schizza) quando premi Race. Impedisce al mod di fare una scansione pesante di tutta la memoria mentre la gara carica.* Quello è per un blocco lungo all'avvio, non per uno scatto mentre guidi.

Uno scatto che si ripete non è una cosa su cui devi tirare a indovinare. Quando un fotogramma ci mette molto più del dovuto, il mod lo scrive nel log insieme al dettaglio di quale parte del proprio lavoro si è mangiata il tempo. **Impostazioni** → **Supporto** → **Vedi registro** apre la cartella. Metti quello nella tua segnalazione e la causa arriva insieme.

In VR c'è un caso in più. Il pannello nel visore dovrebbe aprirsi nei menu e ritirarsi mentre guidi. Se è convinto che tu sia ancora nei menu, continua a rispecchiare la finestra per tutta la gara, e la cosa si sente come uno scatto costante. Il motivo abituale è Shared Memory disattivata in AMS2, che lascia il mod incapace di distinguere una gara da un menu — l'impostazione è in [Impostazioni obbligatorie di AMS2](IT-Required-AMS2-Settings).

## Le pedane dinamiche hanno bisogno della finestra di avvio di Steam

I programmi di compensazione del movimento per una pedana dinamica hanno bisogno che AMS2 sia avviato nella sua modalità OpenXR, e Steam offre quella modalità solo attraverso la propria finestra di scelta. Gli avvii VR diretti dell'app — **SteamVR** e **Oculus VR** — passano oltre quella finestra, quindi non ci arrivano mai.

La strada è **Scegli in Steam**, descritta in **Modalità di avvio** esattamente così: *«Choose in Steam» apre la finestra di avvio di Steam: usala per scegliere la modalità OpenXR di AMS2 (quella che serve ai programmi di compensazione per le pedane dinamiche).* La riga **Runtime VR** la etichetta **Opens Steam's launch picker — OpenXR, motion rigs, OpenComposite**.

Ti costa due cose. Su quella strada il pannello sospeso dentro al visore non viene preparato, perché l'app non può sapere quale opzione hai scelto nella finestra, quindi la carriera la gestisci sul monitor. E l'app non può rispondere alla finestra al posto tuo: se la lasci lì, l'avvio esaurisce il tempo e ti ritrovi **AMS2 non si è avviato in tempo.** mentre Steam aspetta un clic.

## La tastiera del visore non ha lettere accentate

La **Tastiera a schermo** con cui scrivi i nomi di pilota e squadra dentro al visore ha l'alfabeto latino semplice, le cifre, il trattino, il punto e l'apostrofo, più **spazio**, **cancella** e **fatto**. Niente Ñ, niente accenti, di proposito: ogni riga in più è un'altra riga di tasti da sbagliare con lo sguardo.

Se il tuo nome ha bisogno di un carattere che non c'è, scrivilo sul desktop, prima di metterti il visore o a gioco chiuso.

## Le penalità non vengono lette

Il mod guarda la tua gara attraverso il canale di memoria condivisa di AMS2, e quel canale porta un elenco corto: in che posizione stai girando, i giri fatti, se hai avuto un incidente, se un giro è stato invalidato, se sei sotto bandiera nera e quanti danni aerodinamici ha l'auto. È da quell'elenco che viene costruito il verdetto **Gara pulita**.

Le penalità non ci sono. Una penalità per eccesso di velocità ai box, un drive-through, uno stop-and-go: il mod non ne vede nessuna. Nessuna di esse rovina la tua gara pulita, e nessuna compare da nessuna parte in **Risultati**.

Ti costano lo stesso, ma solo attraverso il posto con cui chiudi, e solo se il gioco ha finito di applicarle prima che il mod guardi. La classifica che il mod registra è quella dal vivo nel momento in cui la gara finisce. Una penalità in tempo che il gioco aggiunge dopo al tuo tempo di gara, cambiando l'ordine sulla sua schermata dei risultati, arriva troppo tardi per essere vista. La schermata pre-gara fa lo stesso discorso a proposito dell'uscire prima: *per un risultato pulito, aspetta che siano passati tutti sotto la bandiera.*

## Le tabelle sono archiviate sotto il nome che riporta il gioco

Le classifiche di campionato si accumulano sotto il nome che Automobilista 2 dà di te al mod — il tuo nome Steam o AMS2 — non quello sulla tua scheda pilota. La scheda decide quello che leggi sullo schermo; il gioco decide sotto quale nome le tabelle ti archiviano.

Quando i due smettono di corrispondere ci pensa il mod. Cambia nome sulla scheda e le tabelle si spostano lì per lì; cambia il nome Steam e si spostano la prima volta che il mod vede quello nuovo, prima che venga registrato qualsiasi punteggio. In entrambi i casi unisce le tue righe in ogni tabella di campionato di quella carriera, così resti un pilota solo invece di diventarne due. Il log lo registra: *pilota rinominato… tabella o tabelle di campionato spostate con te.*

Vale la pena conoscere due casi limite. L'unione è un'unione: dove il vecchio nome e quello nuovo hanno tutti e due un risultato per lo stesso appuntamento, sopravvive il migliore e l'altro sparisce, e non si torna indietro. E quello che si sposta sono le tabelle di campionato, cioè punti e posizioni. Nient'altro viene riscritto per corrispondere.

## Due gare a cui non puoi partecipare entrambe

Un appuntamento non occupa solo il suo giorno di gara. Tiene un blocco di giorni attorno, e quanto è largo quel blocco dipende dalla serie: un appuntamento di club o di kart tiene il giorno in cui si corre e nient'altro, uno regionale, GT o stock tiene anche la vigilia, uno di monoposto di vertice tiene l'intero weekend di gara, e uno che dura un giorno pieno o più tiene quasi tutta la settimana attorno. Due appuntamenti si accavallano quando quei blocchi si toccano, quindi un appuntamento del sabato su un circuito può accavallarsi con uno della domenica su un altro.

Stesso giorno e stesso circuito è l'eccezione. Quei due si accavallano solo se gli orari di svolgimento si sovrappongono davvero, ed è ciò che permette a una vera doppia gara di reggere. E una gara da ricordo non si accavalla mai con niente: è tempo libero.

Te lo dicono prima che ti costi qualcosa. **Gara** mette **⚠** su un giorno con accavallamento e l'intestazione li conta, **iscritte: {n} · conflitti: {n}**. Avviarne uno fa comparire **Conflitto di calendario** — *quel giorno hai già {series}. Correre questa segnerà quella gara come DNF. Continuare?* — con **Corri comunque** come pulsante che devi premere tu. **Campionati** segna l'appuntamento a cui hai rinunciato come **Conflitto**, e ogni altra gara di quel giorno su un altro circuito diventa **Altrove** una volta che hai corso, perché la giornata è spesa.

Quel DNF non è una riga vuota. In una serie a cui sei sotto contratto conta come un appuntamento a cui non ti sei presentato: il tuo Rating prende il colpo dell'assenza, la mancanza finisce nella scheda del contratto, e abbastanza assenze fanno strappare il contratto prima della fine della stagione.

## Avvisi di conflitto

Prima di firmare, l'app avvisa dei conflitti con quello che hai già firmato e con le offerte ancora aperte, round per round, calendario della stagione successiva compreso durante una finestra di mercato. Avvisa e non ti blocca.

## I tuoi file Custom AI

Il mod scrive le sue griglie nella cartella dei piloti IA del gioco mentre l'app è aperta, e restituisce la cartella quando la chiudi. Per ogni classe in cui scrive, il tuo file viene prima messo da parte con una copia di sicurezza accanto; chiudendo l'app i file del mod vengono rimossi e i tuoi rimessi al loro posto, così AMS2 avviato da solo corre con i tuoi file. Le griglie vengono riscritte alla successiva apertura dell'app. **Ripristina originali**, in basso a sinistra nella schermata **Gioca**, fa la stessa cosa a mano, in qualsiasi momento: *The career mod writes its own AI grids to UserData\CustomAIDrivers, backing up any file you already had… Close AMS2 first; the mod will rewrite its grids next time you play.* Chiudi il gioco o il pulsante rifiuta — **Chiudi prima Automobilista 2 — i suoi file sono in uso mentre il gioco è in esecuzione.** — e quando lavora riporta cosa ha fatto: **Fatto — {n} file tuoi ripristinati, {n} file della mod rimossi.**

Le classi che il mod non corre mai non vengono mai toccate. Per una classe che corre, però, mentre c'è la griglia del mod il tuo file non è quello che gira: non possono essere tutti e due lo schieramento. Il ripristino te lo restituisce, e il mod riscrive il proprio la prossima volta che giochi, quindi è uno scambio, non una fusione.

Se mettere da parte il tuo file non riesce — file bloccato da qualcosa, un problema di permessi, un disco pieno — per quella classe il mod non scrive niente, piuttosto che rischiare il tuo file. Quell'appuntamento lo corri contro i piloti del gioco invece che contro i nostri.

Un tipo di appuntamento fa correre piloti generici per un altro motivo. I circuiti a basso carico aerodinamico come Monza e Le Mans, e gli ovali, mettono le auto in un altro kit di carrozzeria, e AMS2 a quel punto cerca la griglia sotto un nome di classe diverso. Ogni variante che conosciamo è coperta; se una non lo è, il mod lo dice in pista e nomina la classe nel log perché possa essere aggiunta. [Rivali e griglie](IT-Rivals-And-Grids) ha quel controllo per intero.

## Solo giocatore singolo

Tutto quello che fa il mod è per un giocatore solo. Scrive la tua gara dentro al Custom Race di Automobilista 2, la guarda e ne rilegge il risultato. Non c'è co-op, non c'è carriera condivisa, non c'è nessuna lobby online, e non c'è niente nel progetto che vada in quella direzione.

Andare online dopo una sessione di carriera è uno stacco netto e non un cambio di modalità, e il gioco lo dice sulla schermata pre-gara: *adesso corri online? Chiudi l'app e riavvia prima il gioco.* Così il file del mod esce dalla tua cartella di gioco, che è come dev'essere per una sessione online.

## Se qualcosa non torna

- **«Ho avviato AMS2 da solo e l'app non si è mai collegata»** - il gioco legge il file del mod solo all'avvio, e quel file sta nella tua cartella solo mentre l'app è aperta. Premi **Gioca** e lascia fare all'app.
- **«Voglio avviare in VR senza aprire prima l'app»** - non è possibile. Il collegamento si fa prima che il gioco parta, su monitor come in VR.
- **«La modalità senza bordi mi costa frame e io voglio lo schermo intero»** - non esiste una modalità a schermo intero. Prova invece **Impostazioni** → **Prestazioni** → **Max auto in pista**.
- **«Il gioco fa uno scatto ogni pochi secondi mentre l'app è agganciata»** - **Vedi registro** in **Impostazioni** → **Supporto** dice quale parte del mod sta prendendo troppo tempo su quei fotogrammi. In VR, controlla che Shared Memory sia davvero attiva: con quella spenta il pannello nel visore continua a rispecchiare per tutta la gara invece di ritirarsi.
- **«AMS2 si blocca per un minuto quando premo Race»** - **Low RAM (sperimentale)**, in basso a sinistra nella schermata **Gioca**. Vale dal prossimo avvio del gioco.
- **«La mia compensazione del movimento smette di funzionare quando è l'app ad avviare il gioco»** - ha bisogno della modalità OpenXR di AMS2, che offre solo la finestra di Steam. Metti il runtime su **Scegli in Steam**, e aspettati che su quella strada il pannello nel visore resti spento.
- **«Ho preso una penalità ai box e l'app ha fatto finta di niente»** - le penalità non le legge. La tua gara pulita si giudica su contatti, giri invalidati, bandiere nere e danni; la penalità arriva al mod solo attraverso la posizione con cui chiudi.
- **«Ho chiuso davanti a uno e l'app ci mette al contrario»** - il mod registra la classifica dal vivo a fine gara, quindi una penalità in tempo aggiunta dopo la bandiera non c'è dentro.
- **«Ho cambiato nome e la classifica mi conta due volte»** - rinominare la scheda le unisce sul momento; un cambio di nome Steam le unisce la prima volta che il mod lo vede. Se hanno segnato punti tutti e due i nomi nello stesso appuntamento, all'unione sopravvive solo il risultato migliore.
- **«Ho corso e un'altra serie è andata DNF»** - i giorni occupati si sovrapponevano. La finestra **Conflitto di calendario** lo dice prima che tu avvii, e **Corri comunque** è il pulsante che lo accetta.
- **«Le due gare erano in giorni diversi e una è comunque andata DNF»** - un weekend grosso tiene anche i giorni attorno, non solo il proprio. I segni ⚠ in **Gara** mostrano i giorni che un appuntamento occupa davvero.
- **«L'altra gara di quel giorno adesso dice Elsewhere»** - quel giorno hai già corso altrove. Una gara al giorno, a meno che non sia lo stesso circuito a un orario che non si sovrappone.
- **«L'app mi cancellerà i miei file dei piloti IA?»** - no. Ne viene fatta una copia di sicurezza per classe e **Ripristina originali** nella schermata **Gioca** te li restituisce.
- **«Ho ripristinato i miei file e le griglie del mod sono tornate»** - vengono riscritte la prossima volta che giochi. Il ripristino non è un interruttore di spegnimento.
- **«C'è il co-op o il multigiocatore?»** - no, e non è previsto.
## Vedi anche

- [Agganciarsi ad AMS2](IT-Linking-With-AMS2)
- [Impostazioni obbligatorie di AMS2](IT-Required-AMS2-Settings)
- [Requisiti e compatibilità](IT-Requirements-And-Compatibility)
- [Giocare in VR](IT-Playing-In-VR)
- [Risoluzione dei problemi in VR](IT-VR-Troubleshooting)
- [Rivali e griglie](IT-Rivals-And-Grids)
- [L'orologio e il calendario](IT-The-Clock-And-The-Calendar)
- [Gli eventi speciali](IT-Special-Events)
- [Glossario](IT-Glossary)
- [Risoluzione dei problemi](IT-Troubleshooting)
- [Segnalare un problema](IT-Reporting-A-Bug)

---

[English](Known-Limitations) · [Español](ES-Known-Limitations) · [Português](PT-Known-Limitations) · **Italiano** · [Deutsch](DE-Known-Limitations) · [Français](FR-Known-Limitations) · [Русский](RU-Known-Limitations) · [한국어](KO-Known-Limitations)

_Zero to Apex 0.8.3 - page reviewed 2026-12-22._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
