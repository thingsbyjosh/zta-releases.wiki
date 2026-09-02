# Rennzeiten

Das Protokoll jedes Rennens, das du gefahren bist, und hinter jeder Zeile das komplette Feld mit seinen Rundenzeiten.

## Das Protokoll

Der Reiter **Times** öffnet auf **Race Times**, eine Zeile pro Rennen, das neueste oben. Die Zeile unter dem Titel sagt dir, was du damit anfangen kannst: **Your best lap and race time per race**, solange die Zeilen nur ein Nachweis sind, und **Open a race for the full grid**, sobald sich wenigstens eine davon öffnen lässt.

| Spalte | Was sie zeigt |
|---|---|
| **DATE** | Das Karrieredatum, an dem du gefahren bist: Tag und Monat, dann das Jahr. |
| **TRACK** | Die Strecke und ihre Variante, so wie Automobilista 2 sie benennt. |
| **CLASS** | Die Klasse, die du gefahren bist, mit einem farbigen Punkt für ihre Disziplin. |
| **RESULT** | **P{position} / {field}**, golden für einen Sieg und cyan für ein Podium, oder **DNF**. |
| **BEST LAP** | Deine eigene schnellste Runde dieses Rennens, auf die Tausendstel genau. |
| **RACE TIME** | Deine Gesamtzeit, also die Summe deiner Runden. |

Das Violett in **BEST LAP** ist die Farbe dieser Spalte und keine Behauptung, dass die Runde die schnellste des Rennens war. Violett heißt nur innerhalb eines geöffneten Feldes „schnellste Runde".

Ein Rennen landet hier, wenn die App es abrechnet — was du in dieser Liste siehst, ist also dasselbe Ergebnis, das du auf **Results** gesehen hast. Ein Rennen zu verlassen, bevor dein eigenes Rennen endet, schreibt überhaupt nichts, es erreicht das Protokoll also nie. In die Box zu fahren und aufzugeben ist etwas anderes: Das wird gewertet und landet hier als **DNF**.

Das Protokoll läuft über Saisons und über Serien hinweg: Das Jahr in **DATE** ist es, was 2026 von 2027 trennt, und einen Filter gibt es nicht. Es behält die letzten 80 Rennen und wirft das älteste heraus, wenn ein neues es darüber hinausschiebt — eine erste Saison fällt also irgendwann unten heraus. Es lebt in deinem Spielstand, jedes Fahrerprofil hat also sein eigenes.

Solange nichts protokolliert ist, sagt der Bildschirm **No races yet. Run a race to log your times.**

## Ein Rennen öffnen

Eine Zeile, die sich öffnen lässt, trägt rechts ein **›**, und der Zeiger wird darüber zur Hand. Klick sie an, oder geh darauf und drück Enter. Zeilen ohne den Pfeil haben kein gespeichertes Feld: Das Rennen lief, bevor die App Zeilen pro Fahrer geführt hat, oder die App konnte das Feld bei der Abrechnung nicht lesen. So oder so bleiben sie für immer eine einzelne Zeile.

Die Detailansicht öffnet oben mit Klasse, Strecke, Datum, deinem Ergebnis und deiner Rennzeit, rechts daneben **← BACK**. Darunter liegt das gesamte Feld.

| Spalte | Was sie zeigt |
|---|---|
| **POS** | Die Zielposition, oder **DNF** für ein Auto, das nicht gewertet wurde. |
| **DRIVER** | Der Name des Fahrers. Deine eigene Zeile ist die eingefärbte. |
| **CLASS** | Die Klasse, in der dieses Auto gefahren ist, mit ihrem Disziplinpunkt. In einem Rennen mit einer Klasse für jede Zeile dieselbe. |
| **LAPS** | Absolvierte Runden. |
| **BEST LAP** | Die schnellste Runde dieses Fahrers. Die schnellste des ganzen Rennens steht in Violett. |
| **RACE TIME** | Die Summe der Runden dieses Fahrers. |
| **GAP** | Der Abstand zum Sieger. |

Die Zeilen stehen in der Reihenfolge, in der das Spiel sie gewertet hat, Ausfälle eingeschlossen — ein Auto, das in Runde drei stehen geblieben ist, bleibt also dort, wo das Spiel es hingesetzt hat, statt nach unten geschoben zu werden.

Zwei Dinge zu **RACE TIME** in dieser Tabelle. Es ist eine Summe von Runden und keine Stoppuhr, deshalb kann ein Auto, das weniger Runden gefahren ist, eine kleinere Zahl zeigen als der Sieger: Vergleiche Zeilen über **GAP**, nie über **RACE TIME**. Und ein Strich dort heißt, die App hat für dieses Auto keine Gesamtzeit, weil sie von ihm nie eine abgeschlossene Runde gezählt hat. Ein Ausfall in der Startrunde sieht so aus, und ebenso ein älteres Rennen, das protokolliert wurde, bevor die App Gesamtzeiten für die KI führte.

Deine eigene Zeile trägt den Namen, der jetzt auf deiner Fahrerkarte steht. Benenn deinen Fahrer um, und jedes alte Rennen im Protokoll wird mit dir umbenannt, denn das Protokoll ist deine Bilanz und kein Wortprotokoll.

## Die Spalte GAP und die Zeilen mit —

**GAP** liest sich auf drei Arten: als Zeit für ein Auto in der Runde des Siegers, als **+N L** für ein Auto N Runden zurück, und als **—**, wenn es keinen verlässlichen Wert gibt. Die Zeile des Siegers selbst ist ein Strich, und jeder Ausfall ebenso. Die Fußzeile wiederholt die Regel: *Race time = sum of laps · gap to the winner (laps down shown as +N L)*.

Der Strich in den übrigen Zeilen braucht die Geschichte dahinter. Dein Rennen wird in dem Moment gewertet, in dem zwei Dinge gleichzeitig zutreffen: Du bist aus dem Auto, und der Sieger hat die Linie überquert. Das ist normalerweise der Moment, in dem du selbst über die Linie fährst, während ein Teil des Feldes noch seine letzte Runde dreht. Diese Autos werden mit einer Runde weniger erfasst, als sie am Ende haben werden.

Zählt man in diesem Augenblick naiv die Runden, sieht jeder hinter dir überrundet aus, was Unsinn ist. Deshalb hält die App außerdem fest, ob eine Zeile ein abgeschlossenes Ergebnis war oder ein Auto, das noch im Umlauf war, und sie nennt ein Auto nicht auf Grundlage einer Runde überrundet, die es noch gar nicht beendet hatte. Ein Auto, das noch fährt und auf dem Papier eine Runde hinter dem Sieger liegt, bekommt einen Strich, weil es im echten Rennen in der Runde des Siegers war. Ein Auto, das noch fährt und zwei Runden zurückliegt, bekommt **+1 L**, den ehrlichen Wert. Autos, die die Flagge bereits genommen hatten, werden direkt gezählt.

Ein Strich heißt also „hier gibt es keinen verlässlichen Abstand", niemals „überrundet". Rennen, die protokolliert wurden, bevor die App diese Unterscheidung erfasst hat, werden genauso vorsichtig gelesen — ein Update repariert also auch die alten Zeilen in deinem Protokoll und macht aus einem falschen **+1 L** einen Strich.

## Mehrklassenrennen

In einem Mehrklassenrennen ist das **RESULT** in der Liste deine Position in deiner eigenen Klasse, geteilt durch die Größe deiner eigenen Klasse. Das Feld, das du öffnest, ist das gesamte Feld, alle Klassen zusammen, in der Gesamtwertung. Dass die beiden auseinandergehen, ist so gedacht: Vierter in der Klasse kann Zwölfter auf der Strecke sein.

Jede Zeile im Feld trägt ihre eigene Klasse mit ihrem eigenen Farbpunkt, die Klassen lassen sich also leicht auseinanderhalten. **GAP** misst gegen den Gesamtsieger des Rennens und nicht gegen den Sieger der jeweiligen Klasse — das führende Auto einer langsameren Klasse zeigt also einen echten Rückstand statt eines Strichs.

## Was dieser Bildschirm nicht enthält

Meisterschaftspunkte, Geld, Sponsorenzahlungen und Ratingänderungen stehen nicht hier. Die stehen für das jeweilige Rennen in **Results** und für die Saison in **Championships**. Dies ist nur die sportliche Bilanz: wer wo ins Ziel kam, worin, und wie schnell.

Eine Aufschlüsselung Runde für Runde gibt es nicht. **BEST LAP** ist die schnellste Runde, die jeder Fahrer gesetzt hat, und tiefer geht das Protokoll nicht.

Sagt ein geöffnetes Rennen einmal **No per-driver data for this race.**, dann wurde dieses Rennen ohne sein Feld protokolliert und nur die Zusammenfassungszeile hat überlebt.

## Die Zahl oben rechts

Auf diesem Bildschirm steht wie auf jedem anderen oben rechts dein Name mit der Bezeichnung **REP** und einer vierstelligen Zahl darunter. Diese Zahl ist dein **Rating**, nicht deine Reputationspunkte. Die Bezeichnung sitzt an der falschen Stelle und wird korrigiert. Bis dahin lies diese Ecke als dein Rating.

**Times** zeigt keine der beiden Zahlen. Dein Rating Rennen für Rennen wird in **Profile** unter **Career arc** gezeichnet, aus demselben Protokoll, das dieser Bildschirm auflistet.

## Wenn etwas nicht stimmt

- **„Alle hinter mir sind als überrundet markiert."** Das sollten sie nicht sein, und ein Strich in **GAP** behauptet das auch nicht: Er heißt, die App konnte den Abstand nicht sicher messen. Echte **+1 L** bei Autos, die direkt hinter dir ins Ziel kamen, sind altes Verhalten; aktualisiere, dann lesen sich auch die alten Zeilen in deinem Protokoll richtig.
- **„Diese Zeile lässt sich nicht öffnen."** Kein Pfeil heißt, für dieses Rennen wurde kein Feld gespeichert — entweder lief es, bevor die App Zeilen pro Fahrer geführt hat, oder das Feld war bei der Abrechnung nicht lesbar. Für dieses eine Rennen bringt sie nichts zurück.
- **„Es sagt No races yet, dabei bin ich gefahren."** Diese Meldung deckt sowohl ein leeres Protokoll als auch einen Spielstand ab, den die App nicht lesen konnte. Prüfe, ob das richtige Profil geladen ist und ob der **Hub** deine Karriere zeigt; tut er das und **Times** bleibt leer, sagt **Settings** → **Support** → **Activity log**, warum.
- **„Ein Auto hinter mir hat eine kleinere RACE TIME als ich."** Es ist weniger Runden gefahren. Die Rennzeit ist die Summe der Runden eines Fahrers, sie vergleicht also nur zwischen Autos, die dieselbe Distanz zurückgelegt haben. **GAP** ist die Spalte, die vergleicht.
- **„Meine beste Runde hier ist nicht die, an die ich mich erinnere."** Die App stoppt deine Runden nicht. Sie erfasst die schnellste Runde, die Automobilista 2 jedem Fahrer zuschreibt — was das Spiel als gültige Runde zählt, ist also das, was hier landet. Es zählen nur Runden aus dem Rennen: Eine schnellere Runde aus Training oder Qualifying bleibt draußen.
- **„Meine ersten Rennen sind weg."** Das Protokoll behält die letzten 80. Ältere Rennen fallen heraus, wenn neue dazukommen.
- **„Der Streckenname liest sich seltsam."** Strecke und Variante kommen direkt aus Automobilista 2, eine Variante mit einer Jahreszahl im Namen kommt also mit dieser Jahreszahl an.
- **„Die BEST LAP eines Fahrers zeigt —."** Das Spiel hat diesem Auto nie eine gültige Rennrunde zugeschrieben, und genau so sieht hier ein früher Ausfall aus.
- **„Meine alten Rennen zeigen meinen neuen Fahrernamen."** Das ist Absicht. Das Protokoll folgt deiner aktuellen Identität, statt den damals verwendeten Namen einzufrieren.

## Siehe auch

- [Dein Ergebnis lesen](DE-Reading-Your-Results)
- [Championships](DE-Championships)
- [Der Hub](DE-Hub)
- [Profile](DE-Profile)
- [Glossar](DE-Glossary)
- [Wo dein Speicherstand liegt](DE-Where-Your-Save-Lives)
- [Fehlersuche](DE-Troubleshooting)
- [Bekannte Grenzen](DE-Known-Limitations)

---

[English](Times) · [Español](ES-Times) · [Português](PT-Times) · [Italiano](IT-Times) · **Deutsch** · [Français](FR-Times) · [Русский](RU-Times) · [한국어](KO-Times)

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
