# Wetter und Rennformat

Jedes Rennen, das du startest, wird für dich in Automobilista 2 hineingeschrieben: Länge, Wetter, Boxenregeln, Sessions und Tageszeit. Diese Seite erklärt, was geschrieben wird und welcher Teil davon dir gehört.

## Wo die Regler liegen

**Einstellungen**, dann die Zeile **Rennkonfiguration**, dann **Öffnen**. Reifenverschleiß, Kraftstoffverbrauch und Wetter kannst du auch auf dem Vorrennen-Bildschirm ändern, mit den drei Knöpfen neben der Rennlänge. Das dort gewählte Wetter ist das des Rennens; in einem Sonderevent lässt es sich nur ändern, wenn das Event es nicht festlegt. In den Einstellungen liegen drei Blöcke:

| Block | Worüber er entscheidet |
|---|---|
| **Automatisch oder Übernommen** | Ob die Karriere ein Feld schreibt oder dein eigenes Custom-Race-Setup in Ruhe lässt |
| **Automatische Rennmultiplikatoren** | Reifenverschleiß und Spritverbrauch, skaliert auf die tatsächliche Renndauer. Der Schalter **Safety-Car / Full Course Yellow** sitzt in der letzten Zeile dieses Blocks |
| **Wetter** | Woher das Wetter kommt und welche Sorten auftauchen dürfen |

Die Zeile unter dem ersten Block zieht dessen Grenze: *Applies to calendar races. The calibration race, contract trials and special events always use their own setup.* Diese drei bringen ihr eigenes Format mit, weil bei ihnen das Format der Punkt ist — siehe [Das Kalibrierungsrennen](DE-The-Calibration-Race), [Tryouts](DE-Tryouts) und [Special Events](DE-Special-Events). Der Wetterblock hat seine eigene Grenzzeile, etwas weiter unten. Die Multiplikatoren und das Safety Car sind gar nicht eingegrenzt: Sie gelten für jedes Rennen, das der Mod für dich startet.

## Auto or Inherited

Sechs Felder, je zwei Schaltflächen. **Auto** heißt, die Karriere schreibt den Wert. **Übernommen** heißt, sie schreibt nichts — es läuft also das, worauf dieses Feld zuletzt im Custom Race stand.

| Feld | Was **Auto** schreibt |
|---|---|
| **Startzeit** | Die Uhrzeit, zu der der Lauf in Wirklichkeit beginnt |
| **Zeitverlauf** | Zeitraffer, passend zur gewählten Länge |
| **Startart** | **Stehend** oder **Fliegend**, nach der echten Serie |
| **Boxenregeln** | Pflichtstopp, Nachtanken, Mindestzahl Reifen, Boxengassenlimit |
| **KI-Schwierigkeit** | Können, Aggressivität und Fehler aus deinen **Schwierigkeit**-Einstellungen |
| **Training & Qualifying** | Sessionlängen und Qualifying vor jedem Rennen |

Zwei Dinge deckt die Zeile nicht ab. Ein **Superlizenz-Test** läuft mit maximaler KI, egal was du hier einstellst. Training und Qualifying laufen auch in Echtzeit, wenn das Rennen beschleunigte Zeit nutzt, sie erben also nie den Multiplikator eines früheren Rennens. Und das Wetter fehlt absichtlich: Früher hatte es hier eine Zeile *und* unten einen eigenen Modus, und die Zeile gewann stillschweigend, sodass die Wahl eines Wettermodus nichts bewirkte. Der Modus ist jetzt die einzige Wettersteuerung.

## Renndistanz

**Vor dem Rennen** hat eine Zeile **Rennlänge** mit sechs Schaltflächen: 5 %, 10 %, 25 %, 50 %, 75 %, 100 %. Darunter steht in großer Schrift, was du tatsächlich fahren wirst — Runden oder Minuten und Stunden —, mit dem Prozentsatz klein darunter. Lies die große Zahl, nicht den Prozentsatz: Sie ist es, die dir sagt, dass ein Sechsstundenlauf bei 25 % immer noch anderthalb Stunden dauert.

Ein Prozentsatz, der das Rennen unter drei Runden oder acht Minuten drücken würde, ist ausgegraut und begründet das beim Überfahren mit der Maus: *< 3 laps*, *< 8 min*. 100 % ist nie ausgegraut. Die App merkt sich deine letzte Wahl und bietet sie beim nächsten Rennen wieder an; liegt deine übliche Wahl unter der hier geltenden Untergrenze, fällt sie auf die kürzeste verfügbare Länge zurück.

Bei einem Kalenderlauf kostet dich das Kürzen nichts. Das Preisgeld auf der Karte ist das Preisgeld des Laufs, egal welche Länge du fährst; der Prozentsatz ist eine Komforteinstellung, die deine echte Spielzeit zusammendrückt. Special Events sind die Ausnahme, und sie sagen es unter den Schaltflächen: **Kürzere Dauer → proportional kleinere Belohnung**. Bei einem Event schreibt die Anzeige neben **Rennlänge** die Aufteilung ebenfalls aus — die Länge, die du fahren wirst, dann **Belohnung** und derselbe Prozentsatz.

Steht **Zeitverlauf** auf **Auto**, läuft die Uhr im Rennen schneller, je kürzer du fährst — ein Rennen, das im Dunkeln enden soll, endet also weiterhin im Dunkeln.

### Wenn die Auswahl gesperrt ist

Zur ausgegrauten Auswahl gehört immer ein goldener Schloss-Chip in der Kopfzeile von **Vor dem Rennen**. Drei davon frieren die Länge ein:

- **ASSESSMENT: ALL FIXED** — das Kalibrierungsrennen. Auto, Lackierung und Distanz stehen alle fest, damit die Messung etwas bedeutet.
- **TRYOUT: TEAM CAR** — ein kostenloses Tryout, im Auto des Teams über die eigene Distanz der Probe.
- Eine angenommene Vertretung aus deiner **Posteingang**: Das Team gibt dir für einen Lauf sein Auto, über die Distanz dieses Laufs.

Ein Werksvertrag gehört **nicht** dazu, und ein Special Event auch nicht. **SET BY CONTRACT** legt dein Auto und deine Lackierung fest. **Meisterschafts-Lackierung** legt gar nichts fest — es markiert das Auto und die Farben, in denen du in dieser Serie in dieser Saison schon gefahren bist, und du kannst weiterhin etwas anderes wählen; es kostet dich nur, und die Schaltfläche sagt wie viel. Keiner der beiden Chips rührt die Länge an. Wenn du dich erinnerst, in einer Serie unterschrieben und die Auswahl in der Folgesaison verloren zu haben: Das war ein Fehler und ist behoben — die Distanzauswahl gehört dir in jedem Cockpit.

### Sprint, Feature, Endurance

Jede Kalenderkarte nennt ihr Format neben der Strecke: **Sprint**, **Hauptrennen** oder **Langstrecke**. Das ist keine Verzierung, es ändert die Regeln. Ein Langstreckenlauf bekommt einen Pflichtstopp und Nachtanken, selbst dort, wo das Reglement der Kategorie das Nachtanken verboten hat, denn ein Sechsstundenrennen ohne Stopp ist kein Rennen. Ein Sprintlauf lässt den Pflichtstopp weg, selbst in einer Kategorie, die normalerweise einen hat. Ein Feature-Lauf fährt die Regeln der Kategorie unverändert. Manche Karten tragen zusätzlich **(halbe Punkte)**, die andere Folge des Formats — siehe [Championships](DE-Championships).

## Reifenverschleiß und Sprit

**Automatische Rennmultiplikatoren** hat zwei Schalter, **Reifenverschleiß** und **Kraftstoffverbrauch**, jeweils **An** oder **Übernommen**. Ist einer **An**, erhöht der Mod die Einstellung bei kürzeren Rennen, damit Strategie noch zählt, und stellt nach dem Rennen deine eigene Spieleinstellung wieder her.

Die Skala hängt an der vollen Distanz des jeweiligen Rennens, nicht an einem festen Maßstab: Volle und dreiviertel Distanz laufen authentisch, halbe Distanz verdoppelt, ein Viertel vervierfacht, und beide Multiplikatoren enden bei x5, der höchsten Stufe, die die Menüs von Automobilista 2 anbieten. Weil die Skala am gefahrenen Rennen hängt, kann dein Verbrauch nie über eine Tankfüllung hinausgehen. Sehr kurze Rennen sind der ehrliche Kompromiss: Bei 5 % oder 10 % gleicht der Multiplikator die volle Distanz nicht mehr vollständig aus, aber alles, was geschrieben wird, ist ein Wert, den das Spiel auch wirklich kann.

Die graue Zeile unter den Knöpfen **Rennlänge** zeigt vor dem Start beide Achsen für die gewählte Länge, damit du Setup und Stopp planen kannst. Sie zeigt `x2`, `x4` und so weiter, wo skaliert wird, **Übernommen**, wo du die Zeile auf **Übernommen** gesetzt hast, und **Your setting** bei Längen ohne Skalierung — diese letzte Beschriftung ist ein Überbleibsel älteren Verhaltens, und dort läuft der authentische Verschleiß des Spiels. Bei 5% und 10% schießt die Reifenzahl in dieser Zeile über und zeigt `x7`; gefahren wird mit x5.

Die Beschriftung **Your setting** ist die, die Leute stolpern lässt. Ist ein Schalter **An**, ist die Distanzskala die ganze Wahrheit: Deine eigene Gameplay-Einstellung in Automobilista 2 gilt nur, solange die Zeile auf **Übernommen** steht. Hattest du den Reifenverschleiß im Spiel ausgeschaltet und bist volle Rennen auf frischen Reifen gefahren, ist **Übernommen** das, was du willst; lässt du sie an, bekommst du den authentischen Verschleiß.

## Wetter

**Wetter** hat einen einzigen Regler, **Wetterquelle**, mit drei Stellungen.

| **Wetterquelle** | Was passiert |
|---|---|
| **Zufällig** | Das Spiel würfelt jeden Wetterslot selbst und unabhängig aus. Die Voreinstellung. |
| **Übernommen** | Es wird nichts geschrieben. Es läuft das Wetter deines Custom Race. |
| **Deine Auswahl** | Der Mod baut das Wetter der Session, und zwar nur aus den Sorten, die du angehakt hast. |

**Deine Auswahl** öffnet ein Raster aus vierzehn Kacheln mit den spieleigenen Wetterfotos von Automobilista 2, du erkennst jede also am Bild: **Klar**, **Leicht bewölkt**, **Mäßig bewölkt**, **Stark bewölkt** (stark bewölkt), **Bedeckt** (bedeckt), **Nieselregen**, **Rain** (Regen), **Storm** (Unwetter), **Gewitter**, **Mist** (Dunst), **Hazy** (diesig), **Dunstig mit Regen** (Dunst mit Regen), **Dichter Nebel** (dichter Nebel), **Dichter Nebel mit Regen** (dichter Nebel mit Regen). Eine angehakte Kachel zeigt ihr Foto hell mit einem ausgefüllten Quadrat, eine nicht angehakte wird dunkel und hohl. Alle zusammen abwählen geht nicht.

Nur **Deine Auswahl** gibt dir einen Verlauf. Der Mod zeichnet zuerst eine Kurve für die Session — es wird schlechter, es klart auf, es bleibt gleich, oder es spitzt sich zu und beruhigt sich wieder — und geht sie dann in kleinen Schritten ab, damit sich die Session so bewegt, wie sich echtes Wetter bewegt, statt zwischen Sonne und Gewitter hin und her zu springen. Nebel wird als eigene Familie behandelt und nicht als dickere Wolke, eine neblige Session bleibt also neblig und kann zu Regen aufdicken, und ab und zu zieht eine Front aus dem Nichts auf. Gleichbleibend ist mit Abstand die häufigste Kurve, und Regen kommt vor, ohne die Regel zu sein.

Eine engere Auswahl verengt auch die Schritte, nicht nur den Vorrat: Sind nur zwei Sorten angehakt, sind diese beiden direkte Nachbarn, und die Session bewegt sich zwischen ihnen. Der Verlauf gehört dem Lauf und der Saison, nicht dem Moment des Startens: Derselbe Lauf zieht im selben Jahr immer dieselbe Kurve, und im nächsten Jahr eine andere.

Wie viele Wechsel hineinpassen, hängt von der Session ab. Ein kurzes Qualifying bekommt einen oder zwei, ein einstündiges Rennen bis zu drei, alles jenseits von zwei Stunden immer vier — und Training, Qualifying und Rennen bekommen jeweils ihre eigene Anzahl.

### Was deine Wahl übersteuert

Ein einziger Lauf im gesamten Kalender hat sein Wetter von Hand eingetragen, und er schlägt alle drei Modi: Der Gruppe-C-Lauf in Silverstone im Mai fährt bei **Gewitter**. Ebenso behalten Special Events das Wetter, das ihr Autor ihnen gegeben hat, und zeigen es auf der Eventkarte und in der Zeile **Wetter** des Events, bevor du hineingehst.

### Regen und die KI

Regen bremst das Feld nicht durch ein allgemeines Handicap: Der Wet AI Skill des Spiels bleibt bei 100%, und der Unterschied zwischen den Fahrern im Nassen kommt aus der Regenfähigkeit jedes Einzelnen. Es gibt eine Schwierigkeitszahl pro Kategorie, Regen eingeschlossen; bei starkem Regen berücksichtigen TSI Cup und Kart, wie anders die KI dort fährt. [Schwierigkeit und adaptive KI](DE-Difficulty-And-Adaptive-AI) behandelt die Schwierigkeitszahl selbst.

## Das Safety Car

**Safety-Car / Full Course Yellow** hat drei Stellungen, und die Voreinstellung für eine neue Karriere ist **An**.

- **An** erzwingt die Regel für jedes Rennen: Nach einem Zwischenfall auf der Strecke kann eine Gelbphase über die ganze Strecke ausgerufen werden.
- **Aus** erzwingt das Gegenteil.
- **Übernommen** rührt nichts an, es läuft also das, was in deinem eigenen Custom Race steht.

Tauchen Safety Cars in Rennen auf, in denen du keine erwartet hast, dann macht **An** seine Arbeit über den ganzen Kalender hinweg — es ist keine Regel des einzelnen Laufs. Stell auf **Aus**, um sie loszuwerden, oder auf **Übernommen**, um im Spiel selbst zu entscheiden. Geplante Gelbphasen — die Sorte, die das Spiel unabhängig von Zwischenfällen auf einen Timer legen kann — sind immer aus.

Der Schalter hatte früher zwei Stellungen, und sein „Nein" verhielt sich eher wie „lass es in Ruhe" als wie ein echtes Nein. Hattest du dich mit der alten Variante arrangiert, wurde deine Wahl als ausdrückliches **An** oder **Aus** übernommen.

## Boxenregeln und Starts

Jede Meisterschaft bringt ihre eigenen Regeln mit, und der Mod schreibt sie für jedes Rennen: stehender oder fliegender Start, Pflichtstopp ja oder nein, wie viele Reifen bei diesem Stopp gewechselt werden müssen, ob Nachtanken erlaubt ist und wie hoch das Tempolimit in der Boxengasse ist. Sie folgen dem echten Reglement ihrer Epoche: In der Formel 1 jener Zeit gibt es also keinen Pflichtstopp, ein GT-Fenster zwingt dich zum Stopp, aber nicht zum Reifenwechsel, und die Boxenlimits reichen je nach Meisterschaft von 40 bis 100 km/h — wobei das eigene Limit einer Strecke gewinnt, wo es eines gibt. Deshalb kann ein Stadtkurs mit 60 laufen, während dieselben Autos überall sonst 80 fahren.

Beim Nachtanken lohnt das Hinsehen. Es ist nur dort verboten, wo es wirklich verboten war — in der Formel 1 von 1984 bis 1993 und ab 2010 —, und ein Verbot bindet auch die KI. In einem langen Rennen unter Verbot kannst du tatsächlich einen Gegner ohne Sprit stehen sehen; das ist die Regel bei der Arbeit, kein Fehler. Überall sonst ist Nachtanken erlaubt, was der Realitätstreue nichts kostet, da ohnehin niemand an die Box kommt, wenn kein Stopp vorgeschrieben ist.

Vor jedem Rennen läuft ein Qualifying. Seine Länge richtet sich nach der Kategorie: zehn Minuten für Karts und Clubfahrzeuge, fünfzehn für Tourenwagen und Markenpokale, zwanzig für GT und Formelwagen, fünfundzwanzig für Stock Cars und dreißig — eine Session in Superpole-Länge — für Prototypen und Langstrecke. Das Training bekommt eine Länge aus dem Lauf, aber der Mod schaltet das Training nie ein: Es läuft nur, wenn du es in deinem eigenen Wochenend-Setup aktiviert hast. Deshalb kann in der Übersicht eine Länge mit dem Zusatz ** falls aktiviert** stehen.

## Was du vor Grün lesen kannst

Sobald das Rennen geschrieben ist, legt der Mod ein Panel **ALL SET** auf den Bildschirm des Spiels: *Your race is configured. Some of it will not show here until the race loads, so do not worry if something looks wrong: leave it and hit Start.* Nimm das wörtlich und fass die Einstellungen, die er vorbereitet hat, nicht an.

Daneben listet die Ladeanzeige Zeile für Zeile auf, was geschrieben wurde: **RACE**, **Rivalen**, **KI-Schwierigkeit**, **Wetter**, **Startzeit**, **START**, **Boxenregeln**, **PRACTICE / QUALI**. **Wetter** schreibt die Abfolge in Worten aus, mit Pfeilen zwischen den Zuständen — hier erfährst du also, was auf dich zukommt, denn der Bildschirm **Vor dem Rennen** der App sagt es dir nicht. Ein Feld, das du auf **Übernommen** gestellt hast, zeigt statt eines Wertes **Your setup**.

Konnte etwas nicht angewendet werden, wird aus dem Panel **CHECK THE SETUP** — *We could not apply everything. Check this before hitting Start:* — mit den Namen der Gruppen, die gescheitert sind. Die meisten übernehmen die Bezeichnungen der Ladeanzeige; **CAR** und **TRACK** tauchen nur hier auf, weil Auto und Strecke erst nach dem Laden geprüft und nicht vorab gelistet werden. Das ist dein Signal, zurückzugehen und neu zu starten, statt das Rennen zu beginnen.

## Wenn etwas nicht stimmt

- **„Mist und Haze wirkten vertauscht"** — das war ein Fehler (Name und Bild standen verkehrt), und er ist in 0.8.3 behoben.
- **„Ich habe nur trockenes Wetter angehakt und es hat geregnet"** — prüfe, ob die Quelle auf **Deine Auswahl** steht und nicht auf **Zufällig** oder **Übernommen**, und prüfe den Lauf: Der Gruppe-C-Lauf in Silverstone ist als **Gewitter** eingetragen und übersteuert jeden Modus, ebenso wie das eigene Wetter eines Special Event.
- **„Das Wetter springt immer noch von Sonne zu Gewitter und zurück"** — du bist auf **Zufällig**, der Voreinstellung, die jeden Slot einzeln dem Spiel überlässt. **Deine Auswahl** ist der Modus, der einen Verlauf baut.
- **„Ich habe zwei Wettersorten gewählt und die Session hat sich nie geändert"** — das war ein echter Fehler und ist behoben. Die Session geht jetzt zwischen den angehakten Sorten hin und her, statt die volle Skala abzulaufen und jenseits einer Lücke hängen zu bleiben.
- **„Ich kann die Renndistanz nicht mehr ändern"** — such nach dem goldenen Schloss-Chip in der Kopfzeile von **Vor dem Rennen**. **ASSESSMENT: ALL FIXED**, **TRYOUT: TEAM CAR** und eine angenommene Vertretung legen die Länge fest; **SET BY CONTRACT** und **Meisterschafts-Lackierung** tun das nicht. Wenn ein Werkscockpit die Auswahl ausgraut, läufst du auf einem Build von vor dieser Korrektur.
- **„Ein paar Prozentsätze sind ausgegraut"** — sie würden ein Rennen unter drei Runden oder acht Minuten ergeben. Fahr mit der Maus darüber, dann steht dort, welches von beidem.
- **„Jedes Rennen ist länger als der Tank reicht"** — das war ein echter Fehler: Der Multiplikator maß gegen eine feste Messlatte statt gegen das gefahrene Rennen, sodass ein Vierzehn-Runden-Rennen Sprit für einundzwanzig Runden verlangte. Er hängt jetzt an deiner Distanzwahl, und was du verbrennst, kann nie einen Tank übersteigen. Reicht es immer noch nicht, lies vor dem Start die graue Zeile unter **Rennlänge** oder stell **Kraftstoffverbrauch** auf **Übernommen**.
- **„Der KI ist der Sprit ausgegangen"** — in der Formel 1 von 1984 bis 1993 und ab 2010 ist Nachtanken für alle verboten, die KI eingeschlossen. Das ist das echte Reglement. Andernfalls prüfe dieselbe Verschleißzeile.
- **„Meine Reifen verschleißen nie"** — ist **Reifenverschleiß** **An**, gilt die Distanzskala, und ein volles Rennen läuft mit authentischem Verschleiß. Bleiben die Reifen das ganze Rennen frisch, steht die Zeile auf **Übernommen**, und es läuft deine eigene Verschleiß-Einstellung von Automobilista 2.
- **„Die Verschleißzeile sagt x7, das Spiel zeigt x5"** — die Reifenvorschau schießt bei 5 % und 10 % über. **x5** ist das obere Ende der spieleigenen Skala, und mit x5 läuft das Rennen.
- **„Die Verschleißnotiz sagt Your setting, aber das Spiel zeigt Authentic"** — der Wortlaut ist ein Überbleibsel; bei Längen ohne Skalierung schreibt der Mod authentischen Verschleiß. Stell die Zeile auf **Übernommen**, wenn du deine eigene Einstellung zurückwillst.
- **„In jedem Rennen fährt ein Safety Car"** — **Safety-Car / Full Course Yellow** steht standardmäßig auf **An** und erzwingt die Regel für den gesamten Kalender. **Aus** entfernt sie, **Übernommen** gibt die Entscheidung an dein Custom Race zurück.
- **„Ein Training taucht nie auf"** — der Mod setzt die Länge des Trainings, schaltet es aber nie ein. Aktiviere das Training in deinem eigenen Wochenend-Setup. Genau deshalb sagt die Ladeanzeige ** falls aktiviert**.
- **„Das Rennen war dreimal so lang wie erwartet"** — die große Zahl unter **Rennlänge** ist die Länge, die du fahren wirst; die volle Länge der Serie wird nicht mehr angezeigt. Alles über einer Stunde wird als Stunden und Minuten dargestellt.
- **„CHECK THE SETUP hat WEATHER genannt"** — ein oder mehrere Wetterwerte sind nicht in der Session des Spiels angekommen. Geh aus dem Rennen heraus und starte es neu, statt es zu beginnen.
- **„Das Ladepanel verschwindet nie"** — das ist ein Problem mit Shared Memory, nicht mit dem Format. Das Panel sagt in diesem Fall **SHARED MEMORY OFF**, und [Die Verbindung mit AMS2](DE-Linking-With-AMS2) hat die Lösung.

## Siehe auch

- [Der Vorstartbildschirm](DE-Pre-Race)
- [Settings](DE-Settings)
- [Race](DE-Race)
- [Schwierigkeit und adaptive KI](DE-Difficulty-And-Adaptive-AI)
- [Special Events](DE-Special-Events)
- [Serien und Epochen](DE-Series-And-Eras)
- [Championships](DE-Championships)
- [Das Kalibrierungsrennen](DE-The-Calibration-Race)
- [Tryouts](DE-Tryouts)
- [Dein erstes Rennen, von Anfang bis Ende](DE-Your-First-Race-Start-To-Finish)
- [Die Verbindung mit AMS2](DE-Linking-With-AMS2)
- [Glossar](DE-Glossary)

---

[English](Weather-And-Race-Format) · [Español](ES-Weather-And-Race-Format) · [Português](PT-Weather-And-Race-Format) · [Italiano](IT-Weather-And-Race-Format) · **Deutsch** · [Français](FR-Weather-And-Race-Format) · [Русский](RU-Weather-And-Race-Format) · [한국어](KO-Weather-And-Race-Format)

_Zero to Apex 0.8.3 - page reviewed 2026-12-22._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
