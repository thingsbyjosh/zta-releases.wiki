# Schwierigkeit und adaptive KI

Das KI-Niveau, mit dem jedes Rennen an den Start geht: woher die Zahl kommt, was sie von allein verschiebt und wie du sie dir zurückholst.

## Eine Zahl, zwischen 70 und 120

Auf dieser Seite geht es um eine einzige Größe: die KI-Stärke, die der Mod in dein Rennen schreibt. Sie reicht von 70 bis 120 — das ist die Skala des Kalibrierungsreglers und dieselbe Skala, auf der jede Zeile von **Difficulty by category** (der Aufschlüsselung nach Kategorie) liegt. Etwas außerhalb dieser Spanne schreibt der Mod nie.

Unter **Settings** (Einstellungen) → **Difficulty** (Schwierigkeit) legst du fest, wie diese Zahl zustande kommt. Der Untertitel lautet *Sets the overall challenge*, darunter liegen sechs Karten: **Easy**, **Medium**, **Hard**, **Extreme**, **Adaptive** und **Fixed**.

Mit welchem Wert ein Rennen tatsächlich gestartet ist, kannst du jederzeit nachsehen, ohne dieser Seite ein Wort glauben zu müssen. Während der Mod dein Rennen schreibt, führt das Panel, das er über das Spiel legt, die Zeile **AI DIFFICULTY** mit der Zahl auf, dahinter die Aggressivität als `agr`. Und **Settings** → **Support** → **Activity log** → **View log** öffnet den Ordner, in dem deine Protokolle liegen. Jede Änderung der Schwierigkeit steht dort geschrieben, mit Kategorie, Wert davor und Wert danach.

## Die sechs Modi

| Karte | Was die Zahl bestimmt | Wo sie landet |
|---|---|---|
| **Easy** | Das Niveau der Serie, in die du einsteigst | 70 bis 80 |
| **Medium** | Das Niveau der Serie, in die du einsteigst | 80 bis 90 |
| **Hard** | Das Niveau der Serie, in die du einsteigst | 90 bis 100 |
| **Extreme** | Das Niveau der Serie, in die du einsteigst | 100 bis 120 |
| **Adaptive** | Dein eigenes Tempo, pro Kategorie gespeichert | 70 bis 120 |
| **Fixed** | Du selbst | 70 bis 120 |

Die vier Voreinstellungen sind eine Rampe innerhalb ihres eigenen Bandes. Eine Serie der Stufe 1 bekommt den unteren Rand des Bandes, eine Serie der Stufe 7 den oberen, und die Stufen dazwischen verteilen sich gleichmäßig. Gemeint ist die Stufe der Serie, nicht deine: das **TIER N**, das im **Paddock** an einer Serie steht, und die Stufen **L1** bis **L7** im **Tree**. Das Kalenderjahr spielt dabei keine Rolle. Eine Voreinstellung wird also nicht schwerer, weil eine Saison zu Ende gegangen ist. Sie wird schwerer, wenn du weiter oben auf der Leiter fährst.

Damit erklärt sich auch der Boden, gegen den viele laufen. **Medium** beginnt bei 80 und geht nie darunter, weil 80 der untere Rand seines Bandes ist. **Easy** ist die Voreinstellung, die unter 80 läuft. **Adaptive** und **Fixed** kommen beide bis 70 herunter.

**Fixed** ist der Modus, der alles andere ignoriert. Wählst du ihn aus, wächst der Karte ein Regler, der bei 90 startet, und worauf du ihn stehen lässt, damit läuft jedes Rennen: dieselbe Zahl in einer Einsteiger-Markenpokalserie wie im Werksprototyp, ganz gleich, welche Ergebnisse du einfährst.

Eine Sache versprechen die Karten zu viel. In den Beschreibungen der Voreinstellungen ist von Fahrhilfen, Schäden und Strafen die Rede — *Gentle AI, all assists, no damage*, *Max AI, no assists, full damage and strict penalties*. Der Modus schreibt ausschließlich die KI-Zahl. Fahrhilfen, Schadensmodell und Strafen bleiben in jedem Modus genau so, wie du sie in den Optionen von AMS2 selbst eingestellt hast.

## Adaptive Schwierigkeit

Auf **Adaptive** steht ein neues Profil nach dem Kalibrierungsrennen, und es ist der einzige Modus, der dazulernt.

### Es ist nicht eine Zahl, sondern eine pro Kategorie

Die große Zahl auf der Karte **Adaptive** ist dein Niveau: der Durchschnitt der Kategorien, die du tatsächlich gefahren bist, eine Kategorie eine Stimme, plus dein **Manual trim** (deine manuelle Korrektur). Die Karte sagt es selbst — *Your level: the average across your categories.*

Der Wert, mit dem ein Rennen läuft, ist der Wert dieser Kategorie plus dieselbe Korrektur. Die beiden Zahlen sind deshalb fast nie identisch, und genau das ist der übliche Grund, wenn App und Spiel nicht übereinstimmen.

Fahre mit der Maus über die große Zahl, und **BY CATEGORY** klappt auf: eine Zeile pro Kategorie, mit ihrem Wert, dem Abstand zu deinem Niveau und der Zahl der Rennen, auf denen sie beruht. **See more** öffnet **Difficulty by category**, das vollständige Panel, in dem jede Kategorie auf derselben Skala von 70 bis 120 liegt, mit einer Markierung für dein Niveau — so siehst du auf einen Blick, welche Kategorien hoch und welche tief liegen.

Eine Kategorie, die du nie gefahren bist, hat keinen eigenen Wert. Sie borgt sich dein Niveau. In der Übersicht **BY CATEGORY** steht in ihrer Zeile *from the community · not raced yet*, wo sonst die Zahl der Rennen stünde; in **Difficulty by category** ist sie als **SEEDED** markiert und ihr Wert trägt ein `≈`. Fahre sie einmal, und sie führt ab da ihren eigenen Wert.

Ein paar Kategorien starten mit Absicht abseits der Marke, weil die spieleigene KI dort bekanntermaßen zu weich oder zu hart ist und genügend geteilte Rennen das gezeigt haben. Heute gibt es genau eine: der TSI Cup beginnt zwei Punkte über deinem Niveau, was du als `+2` in seiner Seeded-Zeile siehst, noch bevor du je dort gestartet bist. Sobald du ihn einmal gefahren bist, übernimmt dein eigenes Ergebnis und die Korrektur greift nicht mehr.

### Was ein Rennen ihr beibringt

Nur die Rundenzeit. Die Referenz ist die KI, die in deiner eigenen Klasse um das Podium kämpft, und das Signal ist der Abstand deiner besten Runde zu ihrer. Wo du ins Ziel gekommen bist, wie viele Punkte du geholt hast und wie viel du verdient hast, spielt keine Rolle.

Ein Rennen bringt gar nichts bei, sobald einer dieser Punkte zutrifft:

- Du bist nicht ins Ziel gekommen. Ein Ausfall sagt nichts über das Tempo.
- Du hast keine gültige Runde gesetzt.
- Weniger als drei Gegner in deiner eigenen Klasse haben eine Runde gesetzt. Im Mehrklassenrennen zählt nur deine Klasse.
- Es war ein Tryout, ein **Superlicense Test** oder das Kalibrierungsrennen.
- **AI difficulty** stand unter **Settings** → **Race setup** auf **Inherited**, der Mod weiß also nicht, mit welchem Wert das Rennen gelaufen ist.
- Du bist nicht auf **Adaptive**. Die Voreinstellungen und **Fixed** frieren jede Kategorie dort ein, wo sie steht.

Das Protokoll hält fest, welcher Punkt es war. Eine gesperrte Kategorie steht nicht auf dieser Liste: Das Rennen zählt weiterhin und deine Runde wird weiterhin gemessen, nur die Zahl bleibt stehen.

Ein einzelnes Rennen reißt eine Kategorie auch nicht herum. Jede entscheidet anhand ihrer jüngsten Rennen und nicht anhand des letzten Ergebnisses allein, ein schlechter Nachmittag auf einer unbekannten Strecke wird also überstimmt. Die Ausnahme ist ein klar verlorenes Rennen: Wurdest du mit deutlichem Abstand geschlagen, kommt die Korrektur sofort durch, statt auf zwei weitere Wochenenden zur Bestätigung zu warten.

### Manual trim

**Manual trim** sitzt in der Karte **Adaptive**, sobald diese ausgewählt ist: Minus- und Plus-Schaltflächen um eine vorzeichenbehaftete Zahl, von -5 bis +5. Die Korrektur wirkt auf jede Kategorie obendrauf, und sie ist ein bewusster Versatz, keine Nachbesserung — der Mod weiß, dass du sie verlangt hast, und versucht nicht, sie wieder wegzulernen.

Nimm sie, wenn der Modus den Wert richtig getroffen hat und du trotzdem darüber oder darunter fahren willst.

### Sperren

**See more** → **Difficulty by category** hat ein Schloss in jeder Zeile und oben einen Schalter **Lock all**.

Eine gesperrte Kategorie bewegt sich nicht mehr. Ihre Rennen zählen weiterhin für alles andere — Geld, XP, Meisterschaft, dein Rating —, und das Schloss friert deinen **Manual trim** nicht ein, der weiterhin obendrauf wirkt. Das Panel sagt es unten selbst: *The lock freezes what the mode learns. Your races still count, the manual trim still applies, and the category still counts toward your level.*

Eine Seeded-Kategorie lässt sich nicht einzeln sperren, ihr Schloss ist ausgegraut, und der Grund steht daneben: Sie hat keinen eigenen Wert zum Einfrieren, weil sie noch deinem Niveau folgt. **Lock all** erfasst sie trotzdem, und bei eingeschaltetem **Lock all** startet eine Kategorie, die du zum ersten Mal ausprobierst, auf deinem Niveau und bleibt dort.

## Nach dem Rennen

Auf **Results** liegen zwei Karten zur Schwierigkeit, und sie tun Unterschiedliches.

**How did it feel** fragt *How was the AI pace in this race?* auf einer fünfstufigen Skala von **Way too easy** bis **Way too hard**, mit optionalen Begründungen darunter: *They ran in a tight pack*, *They were spread out, no fight*, *They drove like robots*, *Everyone pitted on the same lap*, *They never defend or overtake*, *The start and first lap*, *Their pace in the wet*, *It was my car or my day, not them*. Die Antwort ist das Ankreuzen auf der Skala; die Schaltfläche **Send** bestätigt nur, dass sie längst gespeichert ist.

Die Wirkung auf dein eigenes Spiel ist mit Absicht klein. Nur die beiden Extreme zählen, nur wenn du dieselbe Antwort zweimal hintereinander in derselben Kategorie gibst, und dann verschiebt sie diese Kategorie um einen einzigen Punkt. Alles dazwischen ändert lokal nichts, und eine Kategorie, die du noch nicht gefahren bist, hat keinen eigenen Wert, den man anstupsen könnte — dort wandert die Antwort also nur nach außen. Auf einer Voreinstellung oder auf **Fixed** bewegt die Antwort überhaupt nichts, und die Karte sagt dir, wohin sie geht: *Your answer goes out with this race when you leave this screen*, oder *Sharing is off, so this stays on your machine and only tunes your own game*.

**Unusual gap** ist die objektive Karte, und sie erscheint nur, wenn der Abstand zu groß war, um ihn zu glauben. Dort steht *You lapped X% faster than the AI fighting for the podium. Too big a gap to take at face value: it can be the track or the class, not your level*, und sie bietet dir das Niveau an, das sie setzen würde, wenn sie dem Rennen glaubte: **Set it to 96** gegen **It was a one off**. Umgekehrt funktioniert es genauso: War die KI die schnellere Seite, beginnt die Karte mit *The AI fighting for the podium lapped X% faster than you*.

Lies die Zeile darunter, bevor du den Bildschirm schließt. Wenn dort *If you do not answer, this race will not count toward the adaptive difficulty* steht, hat der Mod nichts angewendet und wartet auf dich: Ablehnen, Ignorieren oder das Spiel schließen lassen die Kategorie exakt dort, wo sie war. Das ist Absicht, denn hinter einem wilden Abstand steckt meistens ein kaputtes Auto oder ein ruinierter Reifen und keine falsche Schwierigkeit — und ein Unfall soll dich nicht mehrere saubere Wochenenden Aufholarbeit kosten.

Für eine gesperrte Kategorie wird das Angebot nie scharf geschaltet.

## Aggressivität und Fehler

Das sind eigene Einstellungen, und keine von beiden ist die Schwierigkeitszahl.

**AI aggression** unter **Difficulty** in den **Settings** hat fünf Schaltflächen: **Auto**, **Low**, **Medium**, **High** und **Max**. **Auto** landet auf jeder Stufe der Leiter bei **Medium**, und das ist kein Versehen.

Der Grund lohnt sich, bevor du zu **High** greifst. Jeder Gegner in deinem Feld bringt seine eigene Aggressivität mit, aus seinem eigenen Fahrerprofil: Manche verteidigen hart, manche geben nach. Der globale Aggressivitätsregler von AMS2 addiert sich nicht zu diesen Werten, er überschreibt sie. Bei **Max** wird jeder Fahrer im Feld auf volle Aggressivität festgenagelt, bei **High** in ein schmales Band nahe der Spitze gequetscht, und erst ab **Medium** abwärts behält jeder Gegner den Charakter, den er mitbekommen hat. Drehst du auf, bekommst du ein Feld aus lauter gleichen Angreifern.

**Low** schaltet den Kontakt also nicht ab. Es senkt, wie hart das Feld insgesamt angreift und verteidigt; der Gegner, der aggressiv angelegt wurde, ist immer noch das aggressivste Auto auf der Strecke. Und ein Rennen ignoriert die Einstellung vollständig: Ein **Superlicense Test** läuft immer mit maximaler Aggressivität, bei KI 120 und mit abgeschalteten KI-Fehlern des Spiels, weil er schwer zu gewinnen sein soll.

Die Fehler gehören nicht dir, solange **AI difficulty** auf **Auto** steht. Der Mod schreibt die spieleigene Einstellung für KI-Fehler für jedes Rennen: das Maximum in Serien bis Stufe 4, eine Stufe darunter ab Stufe 5. Gegner blockieren die Räder, tragen weit hinaus und verschenken Positionen in den Nachwuchskategorien häufiger als in der Elite, und genau das gehört dazu, damit sich das untere Ende der Leiter auch nach dem unteren Ende anfühlt. Willst du lieber deinen eigenen Wert behalten, stell **AI difficulty** unter **Settings** → **Race setup** auf **Inherited** — das übergibt dir allerdings den ganzen Block, die Schwierigkeit eingeschlossen, und die Kategorie lernt dann nichts mehr.

Regen wird getrennt behandelt. Ist eine Session des Wochenendes nass, sinkt der Regenwert der KI, und zwar umso stärker, je heftiger es schüttet. Die Zahl für trocken bleibt unberührt.

## Was Schwierigkeit wert ist

Das Niveau, auf dem du fährst, gibt es nicht umsonst obendrauf. Jeder Gegner zählt bei hoch eingestellter KI mehr fürs Rating, derselbe Sieg zahlt also einen größeren Sprung, und auch die Reputation aus einem Punkteergebnis skaliert mit dem KI-Niveau. Preisgeld und XP bewegen sich nicht mit: Die richten sich nach der Serie, dem Feld und deiner Platzierung.

Dieses Rating ist die Zahl oben rechts in der App, unter deinem Namen, die mit dem Label **REP** und vier Stellen. Dieses Label steht an der falschen Stelle. **Diese Zahl ist dein Rating, nicht deine Reputationspunkte** — die Reputationspunkte sind die kleine Zahl im **Market**, unter **REPUTATION**. Das Label wird korrigiert; bis dahin lies die Ecke als dein Rating.

## Rennen, die deine Zahl nie verwenden

| Rennen | Womit die KI läuft |
|---|---|
| Das Kalibrierungsrennen | Dem Wert, den du auf dem Regler des Managerbildschirms stehen gelassen hast |
| Ein Tryout | Fest auf 80, für alle gleich |
| **Superlicense Test** | 120, maximale Aggressivität, KI-Fehler aus |
| Alles mit **AI difficulty** auf **Inherited** | Dem, worauf dein eigenes Custom Race zuletzt stand |

Keines dieser vier bringt deinen Kategorien etwas bei.

## Wenn etwas nicht stimmt

- **„Die erste Saison ist viel zu leicht, sogar mit der KI auf 120"** – sieh nach, mit welchem Wert das Rennen wirklich losgefahren ist, auf dem Setup-Panel, das der Mod über das Spiel legt: Dort steht **AI DIFFICULTY**. Hast du 120 in die Menüs von AMS2 selbst eingetippt, hat der Mod das beim Start überschrieben, und genau dafür ist er da. Auf einer Voreinstellung kommt der Wert aus dem Serienniveau, eine Serie der Stufe 1 bekommt also den unteren Rand des Bandes — auf **Extreme** sind das 100, nicht 120. **Fixed** ist der Modus, der überall exakt das fährt, was du einträgst.
- **„Steigt sie nach der ersten Saison?"** – nein. Am Jahreswechsel hängt nichts davon. Eine Voreinstellung steigt, wenn du Serien höherer Stufen fährst, und **Adaptive** steigt, wenn du in einer Kategorie schneller fährst als die Podiumsreferenz.
- **„Die Gegner in meiner Custom-AI-Drivers-Datei stehen bei 0,3 — ist das die Schwierigkeit?"** – nein. Der Wert jedes Gegners dort ist sein Anteil am KI-Niveau, kein eigenes Niveau: Die Spitze des Feldes liegt nahe am oberen Rand der Spanne, das Ende darunter, und diese Streuung ist es, die ein Einsteigerfeld auseinanderziehen und ein Profifeld Stoßstange an Stoßstange ankommen lässt. Ein höheres KI-Niveau hebt das ganze Feld an; an diesen Werten ändert es nichts.
- **„Die adaptive Zahl in der App ist nicht die, die ich im Spiel gesehen habe"** – die große Zahl auf der Karte ist dein Niveau, der Durchschnitt über deine Kategorien, plus die Korrektur. Das Rennen läuft mit dem eigenen Wert der Kategorie plus derselben Korrektur. Fahr mit der Maus darüber, lies **BY CATEGORY** und vergleiche die Zeile der Kategorie, die du gefahren bist.
- **„Warum geht sie nicht unter 80?"** – wenn du auf **Medium** bist, ist 80 konstruktionsbedingt der untere Rand dieses Bandes; **Easy** ist die Voreinstellung, die von 70 bis 80 läuft. Auf **Adaptive** kommt sie bis 70, aber die große Zahl ist ein Durchschnitt, eine einzelne sinkende Kategorie bewegt sie also kaum — lies stattdessen die Zeilen. Und prüfe, ob überhaupt gelernt wird: Eine Kategorie lernt nichts aus einem Rennen, das du aufgegeben hast, aus einem mit weniger als drei Gegnern in deiner Klasse, während sie gesperrt ist oder während **AI difficulty** auf **Inherited** steht.
- **„Ich habe beim Anlegen des Profils Easy gewählt, und die KI ist kein bisschen anders"** – das war **Career pace** (das Karrieretempo), nicht die Schwierigkeit. Es skaliert Geld, REP und XP um ein Viertel nach oben oder unten, es steht für die gesamte Laufzeit dieses Spielstands fest, und die **Settings** zeigen es schreibgeschützt mit dem Hinweis *It does not change the AI on track: that one tunes itself to your pace.* Die KI steckt im Block **Difficulty** darüber.
- **„Die Aggressivität steht auf Low und sie stechen mich trotzdem ab"** – **Low** senkt das gesamte Feld, es entwaffnet nicht die aggressiven Gegner, die ihren Charakter behalten. Prüfe, ob das Rennen ein **Superlicense Test** war, der unabhängig von deinen Einstellungen immer mit maximaler Aggressivität läuft.
- **„Ich habe die KI-Fehler im Spiel niedrig gestellt und sie kommen verändert zurück"** – der Mod schreibt diese Einstellung pro Rennen, solange **AI difficulty** auf **Auto** steht: das Maximum bis Stufe 4, eine Stufe darunter oberhalb. **Inherited** gibt sie dir zurück, zusammen mit der Schwierigkeit.
- **„Eine Kategorie zeigt einen Wert, den ich nie erfahren habe"** – such in der Zeile nach **SEEDED** und *from the community · not raced yet*. Sie folgt deinem Niveau, plus einer Korrektur, falls diese Kategorie eine hat. Dein erstes Rennen dort ersetzt beides.
- **„Die Kategorieschwierigkeit hat sich nach einem Rennen nicht bewegt"** – öffne **Settings** → **Support** → **View log** und lies die Dateien im Ordner, der aufgeht. Ein übersprungenes Rennen hält fest, warum es übersprungen wurde, und ein Rennen, das etwas beigebracht hat, hält den Wert davor und danach fest.
- **„Ich habe Way too easy geantwortet und es ist nichts passiert"** – es braucht dieselbe extreme Antwort zweimal hintereinander in derselben Kategorie. Außerhalb von **Adaptive** tut sie nichts, in einer noch nicht gefahrenen Kategorie nichts und in einer gesperrten nichts.
- **„Ich habe die Karte Unusual gap ignoriert, und die Schwierigkeit blieb stehen"** – so ist es gedacht. Wenn die Karte warnt, dass das Rennen ohne Antwort nicht zählt, wurde nichts angewendet, und die einzige Schaltfläche, die etwas ändert, ist **Set it to**.
- **„Ich habe eine Kategorie gesperrt und mein Niveau hat sich trotzdem geändert"** – die Sperre friert den eigenen Wert dieser Kategorie ein. Sie zählt weiterhin in den Durchschnitt, deine Korrektur wirkt weiterhin obendrauf, und die übrigen Kategorien lernen weiter.

## Siehe auch

- [Settings](DE-Settings)
- [Das Kalibrierungsrennen](DE-The-Calibration-Race)
- [Gegner und Startfelder](DE-Rivals-And-Grids)
- [Dein Ergebnis lesen](DE-Reading-Your-Results)
- [Superlizenzen](DE-Superlicenses)
- [Tryouts](DE-Tryouts)
- [Deinen Fahrer anlegen](DE-Creating-Your-Driver)
- [Wetter und Rennformat](DE-Weather-And-Race-Format)
- [Glossar](DE-Glossary)
- [Fehlersuche](DE-Troubleshooting)

---

[English](Difficulty-And-Adaptive-AI) · [Español](ES-Difficulty-And-Adaptive-AI) · [Português](PT-Difficulty-And-Adaptive-AI) · [Italiano](IT-Difficulty-And-Adaptive-AI) · **Deutsch** · [Français](FR-Difficulty-And-Adaptive-AI) · [Русский](RU-Difficulty-And-Adaptive-AI) · [한국어](KO-Difficulty-And-Adaptive-AI)

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
