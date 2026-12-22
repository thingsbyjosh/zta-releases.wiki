# Tempi di gara

Il registro di ogni gara che hai corso e, dietro ogni riga, la griglia completa con i suoi tempi sul giro.

## Il registro

La scheda **Tempi** si apre su **Tempi di gara**, una riga per gara, la più recente in cima. La riga sotto al titolo dice che cosa puoi farci: **Il tuo miglior giro e tempo gara per ogni gara**, il tuo giro migliore e il tuo tempo di gara per ogni gara, quando le righe sono solo un archivio; **Apri una gara per la griglia completa**, apri una gara per vedere la griglia completa, non appena almeno una di esse è apribile.

| Colonna | Che cosa mostra |
|---|---|
| **DATA** | La data di carriera in cui hai corso: giorno e mese, poi l'anno. |
| **CIRCUITO** | Il circuito e il suo tracciato, con i nomi che usa Automobilista 2. |
| **CLASSE** | La classe che hai guidato, con un punto colorato per la sua disciplina. |
| **RISULTATO** | **P{posizione} / {partecipanti}**, in oro per una vittoria e in ciano per un podio, oppure **DNF**. |
| **MIGLIOR GIRO** | Il tuo giro più veloce di quella gara, al millesimo. |
| **TEMPO GARA** | Il tuo totale, cioè la somma dei tuoi giri. |

Il viola in **MIGLIOR GIRO** è il colore di quella colonna, non l'affermazione che quel giro sia stato il più veloce della gara. Il viola vuol dire «giro più veloce» solo dentro una griglia aperta.

Una gara arriva qui quando l'app la mette a punteggio, quindi quello che vedi in questo elenco è lo stesso risultato che hai visto in **Risultati**. Abbandonare una gara prima che la tua gara finisca non scrive assolutamente nulla, quindi non arriva mai al registro. Ritirarsi ai box è un'altra cosa: quella viene messa a punteggio e arriva qui come **DNF**.

Il registro attraversa stagioni e serie: è l'anno in **DATA** a separare il 2026 dal 2027, e non c'è nessun filtro. Conserva le ultime 80 gare e lascia cadere la più vecchia quando una nuova lo fa traboccare, quindi prima o poi una prima stagione esce dal fondo. Vive nel tuo salvataggio, quindi ogni profilo pilota ha il proprio.

Se non c'è ancora niente in archivio, la schermata dice **Nessuna gara ancora. Corri per registrare i tuoi tempi.**

## Aprire una gara

Una riga apribile porta un **›** a destra, e il puntatore diventa una mano quando ci passi sopra. Cliccala, oppure spostati su di essa e premi Invio. Le righe senza freccia non hanno una griglia archiviata: la gara è stata corsa prima che l'app tenesse le righe per singolo pilota, oppure l'app non è riuscita a leggere il gruppo quando l'ha messa a punteggio. In entrambi i casi restano una riga sola per sempre.

Il dettaglio si apre con classe, circuito, data, il tuo risultato e il tuo tempo di gara lungo la parte alta, e **← INDIETRO** a destra. Sotto c'è tutto il gruppo.

| Colonna | Che cosa mostra |
|---|---|
| **POS** | La posizione d'arrivo, o **DNF** per una vettura non classificata. |
| **PILOTA** | Il nome del pilota. La tua riga è quella colorata. |
| **CLASSE** | La classe in cui quella vettura ha corso, con il punto della disciplina. Uguale per tutte le righe in una gara a classe unica. |
| **GIRI** | I giri completati. |
| **MIGLIOR GIRO** | Il giro più veloce di quel pilota. Il più veloce in assoluto della gara è stampato in viola. |
| **TEMPO GARA** | La somma dei giri di quel pilota. |
| **GAP** | Il distacco dal vincitore. |

Le righe stanno nell'ordine in cui il gioco le ha classificate, ritiri compresi, quindi una vettura ferma al terzo giro resta dove il gioco l'ha messa invece di essere spinta in fondo.

Due cose su **TEMPO GARA** in questa tabella. È una somma di giri, non un cronometro, ed è il motivo per cui una vettura che ha percorso meno giri può mostrare un numero più piccolo di quello del vincitore: confronta le righe con **GAP**, mai con **TEMPO GARA**. E un trattino lì vuol dire che l'app non ha un totale per quella vettura, perché non le ha mai contato un giro completato. Un ritiro nel primo giro si presenta così, e così anche una gara vecchia archiviata prima che l'app tenesse i totali dell'IA.

La tua riga porta il nome che hai adesso sulla scheda pilota. Rinomina il tuo pilota e ogni gara vecchia nel registro si rinomina con te, perché il registro è il tuo archivio e non una trascrizione.

## La colonna GAP, e le righe che dicono —

**GAP** si legge in tre modi: un tempo per una vettura sullo stesso giro del vincitore, **+N L** per una vettura N giri dietro, e **—** quando non c'è una cifra affidabile. La riga del vincitore stesso è un trattino, e lo è ogni ritiro. Il piè di pagina ripete la regola: il tempo di gara è la somma dei giri, il gap è il distacco dal vincitore, e i giri di ritardo si mostrano come **+N L**.

Il trattino sulle altre righe merita la sua spiegazione. La tua gara viene messa a punteggio nell'istante in cui sono vere due cose insieme: tu sei fuori dalla macchina e il vincitore ha tagliato il traguardo. Normalmente è il momento in cui tagli il traguardo tu, con una parte del gruppo ancora impegnata nel suo ultimo giro. Quelle vetture vengono registrate un giro più corte di dove finiranno davvero.

A contare i giri in modo ingenuo in quell'istante, chiunque sia dietro di te sembra doppiato, il che è un'assurdità. Perciò l'app registra anche se una riga era un risultato concluso o una vettura ancora in movimento, e non definisce doppiata una vettura sulla base di un giro che non aveva ancora finito. Una vettura ancora in pista e un giro dietro al vincitore sulla carta riceve un trattino, perché nella gara reale era sullo stesso giro del vincitore. Una vettura ancora in pista e due giri dietro riceve **+1 L**, la cifra onesta. Le vetture che avevano già preso la bandiera sono contate in modo diretto.

Quindi un trattino vuol dire «qui non c'è un distacco affidabile», mai «doppiato». Le gare archiviate prima che l'app cominciasse a registrare questa distinzione sono lette con la stessa prudenza, quindi aggiornare sistema anche le righe vecchie del tuo registro, trasformando un **+1 L** sbagliato in un trattino.

## Gare multiclasse

In una gara multiclasse il **RISULTATO** dell'elenco è la tua posizione nella tua classe, sul numero di vetture della tua classe. La griglia che apri è invece tutto il gruppo, tutte le classi insieme, ordinato in assoluto. È previsto che le due cose non coincidano: quarto di classe può essere dodicesimo sulla strada.

Ogni riga della griglia porta la propria classe con il proprio punto colorato, quindi le classi sono facili da distinguere. **GAP** si misura sul vincitore assoluto della gara, non sul vincitore di ciascuna classe, così la vettura di testa di una classe più lenta mostra un distacco reale invece di un trattino.

## Che cosa questa schermata non contiene

Punti di campionato, denaro, pagamenti degli sponsor e variazioni di punteggio non sono qui. Quelli stanno in **Risultati** per la gara in questione e in **Campionati** per la stagione. Questo è solo l'archivio sportivo: chi è arrivato dove, con che cosa e quanto veloce.

Non c'è un dettaglio giro per giro. **MIGLIOR GIRO** è il giro più veloce segnato da ciascun pilota, e più a fondo di così il registro non va.

Se una gara aperta dice **Nessun dato per pilota in questa gara.**, quella gara è stata archiviata senza la sua griglia e ne è sopravvissuta solo la riga di riepilogo.

## Il numero nell'angolo in alto a destra

Su questa schermata, come su tutte, in alto a destra ci sono **RATING** e un numero di quattro cifre sotto il tuo nome: il tuo livello sportivo, non i tuoi punti reputazione.

**Tempi** non mostra nessuno dei due come storico. Il tuo Rating gara per gara è disegnato in **Profilo**, sotto **Traiettoria di carriera**, a partire dallo stesso registro che questa schermata elenca.

## Se qualcosa non torna

- **«Tutti quelli dietro di me risultano doppiati.»** Non dovrebbero, e un trattino in **GAP** non è quell'affermazione: vuol dire che l'app non è riuscita a misurare il distacco in modo sicuro. Un **+1 L** vero sulle vetture arrivate subito dietro di te è un comportamento vecchio; aggiorna, e anche le righe vecchie del tuo registro si leggeranno correttamente.
- **«Questa riga non si apre.»** Nessuna freccia vuol dire nessuna griglia archiviata per quella gara, o perché è stata corsa prima che l'app tenesse le righe per singolo pilota o perché il gruppo non è stato leggibile al momento del punteggio. Per quella gara non c'è niente da recuperare.
- **«Dice No races yet e io ho corso.»** Quel messaggio copre sia un registro vuoto sia un salvataggio che l'app non è riuscita a leggere. Verifica che sia caricato il profilo giusto e che l'**Hub** mostri la tua carriera; se lo mostra e **Tempi** resta vuoto, **Impostazioni** → **Supporto** → **Registro attività** dice perché.
- **«Una vettura dietro di me ha un RACE TIME più basso del mio.»** Ha percorso meno giri. Il tempo di gara è la somma dei giri di un pilota, quindi confronta solo vetture che hanno coperto la stessa distanza. La colonna che confronta è **GAP**.
- **«Il mio giro migliore qui non è quello che ricordo di aver fatto.»** L'app non cronometra i tuoi giri. Registra il giro più veloce che Automobilista 2 accredita a ciascun pilota, quindi quello che il gioco considera giro valido è quello che finisce qui. Contano solo i giri della gara: un giro più rapido fatto nelle libere o in qualifica resta fuori.
- **«Le mie gare più vecchie sono sparite.»** Il registro conserva le ultime 80. Le più vecchie escono man mano che ne arrivano di nuove.
- **«Il nome della pista si legge in modo strano.»** Circuito e tracciato arrivano direttamente da Automobilista 2, quindi un tracciato che ha un anno nel nome arriva con l'anno attaccato.
- **«Il BEST LAP di un pilota dice —.»** Il gioco non ha mai accreditato a quella vettura un giro valido in gara, ed è l'aspetto che ha qui un ritiro precoce.
- **«Le mie gare vecchie mostrano il nome nuovo del pilota.»** È voluto. Il registro segue la tua identità attuale invece di congelare il nome che usavi all'epoca.

## Vedi anche

- [Leggere i tuoi risultati](IT-Reading-Your-Results)
- [Championships](IT-Championships)
- [Hub](IT-Hub)
- [Profile](IT-Profile)
- [Glossario](IT-Glossary)
- [Dove vive il tuo salvataggio](IT-Where-Your-Save-Lives)
- [Risoluzione dei problemi](IT-Troubleshooting)
- [Limiti noti](IT-Known-Limitations)

---

[English](Times) · [Español](ES-Times) · [Português](PT-Times) · **Italiano** · [Deutsch](DE-Times) · [Français](FR-Times) · [Русский](RU-Times) · [한국어](KO-Times)

_Zero to Apex 0.8.3 - page reviewed 2026-12-22._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
