# Meteo e formato di gara

Ogni gara che lanci viene scritta dentro Automobilista 2 al posto tuo: durata, meteo, regole dei box, sessioni e ora del giorno. Questa pagina racconta che cosa viene scritto e quale parte resta in mano tua.

## Dove stanno i comandi

**Impostazioni**, poi la riga **Setup gara**, poi **Apri**. Puoi cambiare usura gomme, consumo di carburante e meteo anche dalla schermata pre-gara, con i tre pulsanti accanto alla lunghezza della gara. Il meteo che scegli lì è quello che la gara usa; in un evento speciale si può cambiare solo quando l'evento non lo imposta. In Settings vivono tre blocchi:

| Blocco | Che cosa decide |
|---|---|
| **Auto o Ereditato** | Se la carriera scrive un campo oppure lascia in pace la tua configurazione di Custom Race |
| **Moltiplicatori automatici** | Usura gomme e consumo scalati sulla durata reale della gara. L'interruttore **Safety car / Full Course Yellow** sta sull'ultima riga di questo blocco |
| **Meteo** | Da dove arriva il meteo e quali tipi possono presentarsi |

La riga sotto il primo blocco ne traccia il confine: vale per le gare di calendario, mentre la gara di calibrazione, le prove per un contratto e gli eventi speciali usano sempre la propria configurazione. Quei tre casi hanno un formato proprio perché lì il formato è il punto della prova — vedi [La gara di calibrazione](IT-The-Calibration-Race), [I provini](IT-Tryouts) e [Gli eventi speciali](IT-Special-Events). Il blocco del meteo ha una riga di confine tutta sua, poco più in basso. I moltiplicatori e la safety car non hanno confini: valgono per ogni gara che il mod lancia per te.

## Auto o Ereditato

Sei campi, due pulsanti ciascuno. **Auto** vuol dire che il valore lo scrive la carriera. **Ereditato** vuol dire che non scrive nulla, quindi vale l'ultimo valore impostato in Custom Race.

| Campo | Che cosa scrive **Auto** |
|---|---|
| **Ora di inizio** | L'ora in cui il round comincia davvero |
| **Progressione oraria** | Accelerazione dell'orologio adeguata alla durata che hai scelto |
| **Tipo di partenza** | **Da fermo** o **Lanciata**, secondo la serie reale |
| **Regole box** | Sosta obbligatoria, rifornimento, gomme minime, limite in corsia box |
| **Difficoltà IA** | Abilità, aggressività ed errori dalle tue impostazioni di **Difficoltà** |
| **Prove libere e qualifiche** | Durata delle sessioni, e qualifica a ogni gara |

Due cose che la riga non copre. Un **TEST DI SUPERLICENZA** gira con l'IA al massimo qualunque cosa tu imposti qui. Anche prove libere e qualifiche scorrono in tempo reale quando la gara usa il tempo accelerato, così non ereditano mai il moltiplicatore di una gara precedente. E il meteo manca di proposito: un tempo aveva una riga qui *e* una modalità propria più in basso, e la riga vinceva in silenzio, per cui scegliere una modalità meteo non serviva a niente. Oggi l'unico comando del meteo è la modalità.

## Durata della gara

**Pre-gara** ha una riga **DURATA GARA** con sei pulsanti: 5%, 10%, 25%, 50%, 75%, 100%. Sotto, a caratteri grandi, c'è la distanza che guiderai davvero — giri, oppure minuti e ore — con la percentuale in piccolo sotto. Leggi il numero grande, non la percentuale: è quello che ti ricorda che un round di sei ore al 25% è comunque un'ora e mezza.

Una percentuale che porterebbe la gara sotto i tre giri o gli otto minuti è disattivata e ne spiega il motivo al passaggio del puntatore: *< 3 laps*, *< 8 min*. Il 100% non è mai disattivato. L'app ricorda la tua ultima scelta e te la ripropone alla gara successiva, scendendo alla durata più corta disponibile se quella abituale è sotto il minimo di quel round.

Accorciare non ti costa nulla in un round di calendario. Il premio sulla scheda è quello del round qualunque distanza tu guidi; la percentuale è una comodità che comprime il tuo tempo reale di gioco. Gli eventi speciali fanno eccezione, e lo dicono sotto ai pulsanti: **Durata minore → ricompensa proporzionalmente minore**. In un evento la riga accanto a **DURATA GARA** esplicita anche la divisione: la distanza che guiderai, poi **ricompensa** con la stessa percentuale.

Con **Progressione oraria** su **Auto**, l'orologio in gara accelera man mano che accorci, così una gara che dovrebbe finire al buio finisce comunque al buio.

### Quando il selettore è bloccato

Il selettore grigio arriva sempre insieme a un lucchetto dorato nell'intestazione di **Pre-gara**. Tre di questi congelano la durata:

- **MISURAZIONE: TUTTO FISSO** — la gara di calibrazione. Vettura, livrea e distanza sono tutte fisse perché la misura abbia senso.
- **TRYOUT: TEAM CAR** — un tryout gratuito, corso con la vettura della squadra sulla distanza propria della prova.
- Una sostituzione accettata dalla tua **Posta**: il team ti affida la sua vettura per un round, sulla distanza di quel round.

Un contratto da pilota ufficiale **non** è uno di questi, e nemmeno un evento speciale. **FISSATO DA CONTRATTO** fissa vettura e livrea. **LIVREA DEL CAMPIONATO** non fissa niente: segnala la vettura e i colori con cui hai già corso in quella serie quest'anno, e puoi comunque sceglierne altri; ti costa e basta, e il pulsante ti dice quanto. Nessuno dei due lucchetti tocca la durata. Se ricordi di aver firmato in una serie e di aver perso il selettore l'anno dopo, era un difetto ed è stato corretto: il selettore della distanza è tuo in qualunque sedile.

### Sprint, Feature, Endurance

Ogni scheda di calendario indica il proprio formato accanto al circuito: **Sprint**, **Principale** o **Endurance**. Non è un fregio, cambia le regole. Un round di durata prende sosta obbligatoria e rifornimento anche dove il regolamento della categoria vietava il rifornimento, perché sei ore senza sosta non sono una gara. Un round sprint toglie la sosta obbligatoria anche in una categoria che normalmente ce l'ha. Un round feature corre le regole della categoria senza toccarle. Qualche scheda porta anche **(1/2 punti)**, che è l'altra conseguenza del formato — vedi [Championships](IT-Championships).

## Usura gomme e benzina

**Moltiplicatori automatici** ha due interruttori, **Usura gomme** e **Consumo di carburante**, ciascuno su **ON** o **Ereditato**. Con uno su **ON**, il mod alza quel valore nelle gare corte perché la strategia continui a contare, e a fine gara rimette l'impostazione del tuo gioco.

La scala è legata alla distanza piena di quella gara e non a un metro fisso: distanza piena e tre quarti girano autentiche, metà distanza raddoppia, un quarto quadruplica, ed entrambi i moltiplicatori si fermano a x5, il gradino più alto che offrono i menu di Automobilista 2. Siccome la scala è ancorata alla gara che stai correndo, quello che consumi non può mai superare un pieno. Le gare molto corte sono il compromesso dichiarato: al 5% o al 10% il moltiplicatore non compensa più del tutto la distanza piena, ma tutto ciò che viene scritto è un valore che il gioco sa davvero eseguire.

La riga grigia sotto ai pulsanti di **DURATA GARA** anticipa entrambi gli assi per la durata che hai selezionato, prima del lancio, così puoi preparare un setup e una sosta. Riporta `x2`, `x4` e così via dove scala, **Ereditato** dove hai messo quella riga su **Ereditato** e **Your setting** alle durate che non hanno bisogno di scalare — quest'ultima dicitura è un residuo di come funzionava prima: lì gira l'usura autentica del gioco. Al 5% e al 10% il valore delle gomme su quella riga eccede e segna `x7`; la gara però corre a x5.

L'etichetta **Your setting** è quella che trae in inganno. Con un interruttore su **ON**, la scala per distanza è tutta la verità: la tua impostazione di Automobilista 2 comanda solo mentre la riga è su **Ereditato**. Se avevi l'usura gomme disattivata nel gioco e correvi a distanza piena con gomme sempre fresche, quello che vuoi è mettere la riga su **Ereditato**; lasciarlo acceso ti darà l'usura autentica.

## Meteo

**Meteo** ha un comando solo, **Fonte meteo**, con tre posizioni.

| **Fonte meteo** | Che cosa succede |
|---|---|
| **Casuale** | Il gioco tira da sé ogni slot meteo, in modo indipendente. È la posizione predefinita. |
| **Ereditato** | Non viene scritto niente. Vale il meteo della tua Custom Race. |
| **Le tue scelte** | Il mod costruisce il meteo della sessione usando solo i tipi che spunti. |

**Le tue scelte** apre una griglia di quattordici riquadri con le fotografie meteo di Automobilista 2, così riconosci ognuno dall'immagine: **Cancella**, **Parzialmente nuvoloso**, **Nuvolosità media**, **Molto nuvoloso**, **Coperto**, **Pioviggine**, **Pioggia**, **Temporale**, **Temporale elettrico**, **Foschia**, **Caligine**, **Foschia con pioggia**, **Nebbia fitta**, **Nebbia fitta con pioggia**. Un riquadro spuntato mostra la foto illuminata con un quadratino pieno; uno non spuntato si spegne e resta vuoto. Non puoi toglierli tutti.

Solo **Le tue scelte** ti dà un arco. Il mod disegna prima una forma per la sessione — peggiora, migliora, resta stabile, oppure sale a un massimo e poi si allenta — e poi la percorre a piccoli passi, così la sessione si muove come si muove il tempo vero invece di saltare fra sole e temporale. La nebbia è trattata come una famiglia a sé e non come una nuvolosità più densa, quindi una sessione nebbiosa resta nebbiosa e può ispessirsi in pioggia, e ogni tanto arriva un fronte dal nulla. La forma stabile è di gran lunga la più comune, e la pioggia si presenta senza essere la norma.

Spuntare una selezione più stretta restringe i passi, non solo il repertorio: con due soli tipi spuntati, quei due diventano vicini di casa e la sessione si muove fra loro. L'arco appartiene al round e alla stagione, non al momento in cui lanci: lo stesso round pesca sempre la stessa forma nello stesso anno, e una diversa l'anno dopo.

Quanti cambiamenti ci stiano dipende dalla sessione. Una qualifica breve ne prende uno o due, una gara di un'ora fino a tre, tutto ciò che supera le due ore ne prende sempre quattro — e prove libere, qualifica e gara hanno ciascuna il proprio conteggio.

### Che cosa scavalca la tua scelta

Un solo round di tutto il calendario ha il meteo scritto a mano, e batte tutte e tre le modalità: il round del Gruppo C a Silverstone di maggio corre con **Temporale elettrico**. Anche gli eventi speciali tengono il meteo deciso dal loro autore, e lo mostrano sulla scheda dell'evento e nella riga **Meteo** dell'evento prima che tu entri.

### La pioggia e l'IA

La pioggia non rallenta il gruppo con una penalizzazione generale: il Wet AI Skill del gioco resta al 100%, e la differenza tra i piloti sul bagnato viene dall'abilità di ciascuno. C'è un solo numero di difficoltà per categoria, pioggia inclusa; con pioggia forte, TSI Cup e karting tengono conto di quanto diversamente guida lì l'IA. [Difficoltà e IA adattiva](IT-Difficulty-And-Adaptive-AI) tratta il numero di difficoltà.

## La safety car

**Safety car / Full Course Yellow** ha tre posizioni, e per una carriera nuova la predefinita è **ON**.

- **ON** impone la regola a ogni gara: dopo un incidente in pista può scattare una bandiera gialla su tutto il tracciato.
- **No** la impedisce sempre.
- **Ereditato** non la tocca mai, quindi vale quello che hai impostato nella tua Custom Race.

Se ti compaiono safety car in gare dove non te le aspettavi, è **ON** che fa il suo lavoro su tutto il calendario, non una regola del singolo round. Portala su **No** per liberartene, o su **Ereditato** per deciderla tu nel gioco. Le bandiere gialle programmate — quelle che il gioco può far scattare a tempo a prescindere dagli incidenti — sono sempre spente.

L'interruttore un tempo aveva due posizioni, e il suo «no» somigliava più a un «lascia stare» che a un no vero. Se ti eri fatto una ragione di come funzionava prima, la tua scelta è stata riportata come **ON** o **No** esplicito, quello che avevi.

## Regole dei box e partenze

Ogni campionato porta le proprie regole e il mod le scrive per ogni gara: partenza da fermo o lanciata, sosta obbligatoria o no, quante gomme vanno cambiate a quella sosta, se il rifornimento è consentito e il limite di velocità in corsia box. Seguono i regolamenti reali dell'epoca, quindi nella Formula 1 d'epoca non c'è sosta obbligatoria, una finestra GT ti obbliga a fermarti ma non a cambiare gomme, e i limiti in corsia box vanno dai 40 ai 100 km/h a seconda del campionato — con il limite del circuito che vince dove esiste, ed è il motivo per cui un round cittadino può correre a 60 mentre le stesse vetture corrono a 80 ovunque.

Il rifornimento è la voce da tenere d'occhio. È vietato solo dove lo era davvero — in Formula 1 dal 1984 al 1993 e dal 2010 in poi — e un divieto vincola anche l'IA. In una gara lunga sotto divieto può capitare sul serio di vedere un rivale fermo a secco: è la regola che funziona, non un guasto. Altrove il rifornimento è consentito, il che non costa nulla in realismo visto che nessuno si ferma se la sosta non è obbligatoria.

La qualifica si corre prima di ogni gara. La sua durata segue la categoria: dieci minuti per kart e vetture da club, quindici per turismo e monomarca, venti per GT e monoposto, venticinque per gli stock car e trenta — una superpole vera e propria — per prototipi e gare di durata. Le prove libere ricevono una durata dal round, ma il mod non le accende mai: si corrono solo se le hai abilitate nella tua configurazione del weekend, ed è per questo che il riepilogo può indicare una durata seguita da **se attiva**, cioè «se abilitate».

## Che cosa puoi leggere prima del semaforo verde

Quando la gara è stata scritta, il mod mette sullo schermo del gioco un pannello **TUTTO PRONTO**: la tua gara è configurata, una parte non comparirà qui finché la gara non carica, quindi non preoccuparti se qualcosa sembra sbagliato — lascia stare e premi Start. Prendilo alla lettera, e non toccare le impostazioni che ha preparato.

Accanto, la schermata di caricamento elenca riga per riga quello che è stato scritto: **GARA**, **RIVALI**, **DIFFICOLTÀ IA**, **METEO**, **ORA DI INIZIO**, **INIZIA**, **REGOLE BOX**, **PROVE / QUALI**. **METEO** scrive la sequenza a parole con le frecce fra uno stato e l'altro, quindi è qui che scopri che cosa ti aspetta: la schermata **Pre-gara** dell'app non te lo dice. Un campo che hai messo su **Ereditato** riporta **La tua configurazione** al posto di un valore.

Se qualcosa non è stato possibile applicarlo, il pannello diventa **CONTROLLA IL SETUP** — non siamo riusciti ad applicare tutto, controlla prima di premere Start — e nomina i gruppi falliti. Quasi tutti riusano le etichette della schermata di caricamento; **AUTO** e **CIRCUITO** compaiono solo qui, perché vettura e circuito vengono verificati dopo l'atterraggio invece che elencati all'inizio. È il segnale per uscire e rilanciare invece di partire.

## Se qualcosa non torna

- **«Mist e Haze sembravano scambiati»** — era un difetto (nome e immagine erano al contrario) ed è corretto nella 0.8.3.
- **«Avevo spuntato solo meteo asciutto e ha piovuto»** — verifica che la sorgente sia su **Le tue scelte** e non su **Casuale** o **Ereditato**, e verifica il round: quello del Gruppo C a Silverstone è scritto a mano come **Temporale elettrico** e scavalca ogni modalità, come fa il meteo proprio di un evento speciale.
- **«Il tempo continua a saltare da sole a temporale e ritorno»** — sei su **Casuale**, che è la predefinita e affida ogni slot al gioco separatamente. La modalità che costruisce un arco è **Le tue scelte**.
- **«Ho scelto due tipi di meteo e la sessione non è mai cambiata»** — era un difetto vero ed è stato corretto. Ora la sessione si muove fra i tipi che hai spuntato invece di percorrere tutta la scala e restare incagliata dall'altra parte di un buco.
- **«Non riesco più a cambiare la distanza di gara»** — cerca il lucchetto dorato nell'intestazione di **Pre-gara**. **MISURAZIONE: TUTTO FISSO**, **TRYOUT: TEAM CAR** e una sostituzione accettata fissano la durata; **FISSATO DA CONTRATTO** e **LIVREA DEL CAMPIONATO** no. Se è un sedile da ufficiale a renderti grigio il selettore, sei su una versione precedente alla correzione.
- **«Alcune percentuali sono grigie»** — produrrebbero una gara sotto i tre giri o gli otto minuti. Passaci sopra e te lo dice.
- **«Ogni gara è più lunga di quanto duri il serbatoio»** — era un difetto vero: il moltiplicatore si misurava su un metro fisso invece che sulla gara in corso, quindi una gara da quattordici giri chiedeva benzina per ventuno. Ora è legato alla distanza che scegli, e quello che consumi non può superare un pieno. Se ancora non arrivi in fondo, leggi la riga grigia sotto **DURATA GARA** prima di lanciare, oppure metti **Consumo di carburante** su **Ereditato**.
- **«L'IA è rimasta a secco»** — in Formula 1 dal 1984 al 1993 e dal 2010 in poi il rifornimento è vietato per tutti, IA compresa. È il regolamento reale. Altrove, controlla la stessa riga sui consumi.
- **«Le mie gomme non si consumano mai»** — con **Usura gomme** su **ON** comanda la scala per distanza, e una gara a distanza piena corre con usura autentica. Se le gomme restano fresche per tutta la gara, la riga è su **Ereditato** e sta girando la tua impostazione di Automobilista 2.
- **«La riga dice x7 ma il gioco mostra x5»** — l'anteprima delle gomme eccede al 5% e al 10%. **x5** è il massimo della scala del gioco, e la gara corre a x5.
- **«La nota dice Your setting ma il gioco mostra Authentic»** — la dicitura è un residuo; alle durate che non hanno bisogno di scalare il mod scrive usura autentica. Se rivuoi la tua impostazione, porta la riga su **Ereditato**.
- **«C'è la safety car in ogni gara»** — **Safety car / Full Course Yellow** parte da **ON** e impone la regola su tutto il calendario. **No** la toglie, **Ereditato** restituisce la decisione alla tua Custom Race.
- **«Le prove libere non compaiono mai»** — il mod ne imposta la durata ma non le accende mai. Abilita le prove nella tua configurazione del weekend. Per questo la schermata di caricamento scrive **se attiva**.
- **«La gara era tre volte più lunga del previsto»** — il numero grande sotto **DURATA GARA** è la distanza che guiderai; la distanza piena della serie non viene più mostrata. Tutto ciò che supera l'ora è indicato in ore e minuti.
- **«CONTROLLA IL SETUP ha nominato WEATHER»** — uno o più valori del meteo non sono arrivati nella sessione del gioco. Esci dalla gara e rilanciala invece di partire.
- **«Il pannello di caricamento non se ne va più»** — è un problema di Shared Memory, non di formato. In quel caso il pannello dice **SHARED MEMORY DISATTIVATA**, e il rimedio è in [Agganciarsi ad AMS2](IT-Linking-With-AMS2).

## Vedi anche

- [La schermata di pre-gara](IT-Pre-Race)
- [Settings](IT-Settings)
- [Race](IT-Race)
- [Difficoltà e IA adattiva](IT-Difficulty-And-Adaptive-AI)
- [Gli eventi speciali](IT-Special-Events)
- [Serie ed epoche](IT-Series-And-Eras)
- [Championships](IT-Championships)
- [La gara di calibrazione](IT-The-Calibration-Race)
- [I provini](IT-Tryouts)
- [La tua prima gara, dall'inizio alla fine](IT-Your-First-Race-Start-To-Finish)
- [Agganciarsi ad AMS2](IT-Linking-With-AMS2)
- [Glossario](IT-Glossary)

---

[English](Weather-And-Race-Format) · [Español](ES-Weather-And-Race-Format) · [Português](PT-Weather-And-Race-Format) · **Italiano** · [Deutsch](DE-Weather-And-Race-Format) · [Français](FR-Weather-And-Race-Format) · [Русский](RU-Weather-And-Race-Format) · [한국어](KO-Weather-And-Race-Format)

_Zero to Apex 0.8.3 - page reviewed 2026-12-22._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
