# Gegner und Startfelder

Wer neben dir in der Startaufstellung steht, wie viele es sind, wie schnell sie sind und wie sie Rennen fahren.

## Das Startfeld wird geschrieben, bevor das Spiel startet

Jede Klasse, die die Karriere fährt, hat ihr eigenes Feld aus namentlich bekannten Fahrern. Die App schreibt diese Felder jedes Mal, wenn du **Spielen** drückst, in `UserData\CustomAIDrivers` in deinem Automobilista-2-Ordner, kurz bevor Steam das Spiel öffnet.

Die App schreibt diesen Ordner, und ändern sich die Fahreraufstellungen, während AMS2 läuft, lädt sie sie im Spiel neu und bittet nur um einen Neustart, wenn das scheitert. Fast alles andere auf dieser Seite folgt daraus, was in diesen Dateien steht.

Kann dieses Neuladen die Aufstellungen auf der Strecke nicht auf den neuesten Stand bringen, sagt die App das in der oberen Leiste: **Die Aufstellungen auf der Strecke sind veraltet** — *Seit dem Start von AMS2 haben Fahrer das Cockpit gewechselt. Das Spiel liest die Aufstellungen nur beim Start, starte es also neu, um gegen die neuen Aufstellungen zu fahren* — mit einem Knopf **AMS2 jetzt neu starten**. Während eines Rennens, das du bereits gestartet hast, bietet sie das nie an.

## Wer da draußen unterwegs ist

Drei Sorten von Fahrern teilen sich dein Startfeld.

**Das echte Feld der Serie.** Die Leute, die diese Meisterschaft tatsächlich gefahren sind, mit ihren eigenen Namen und ihren eigenen Flaggen. In den Saisons, die mit einer festgeschriebenen Aufstellung ausgeliefert werden — historische wie moderne —, behält jeder Fahrer außerdem seine eigene Startnummer und seine eigene Lackierung das ganze Jahr über, das Auto neben dir wechselt also nicht von Lauf zu Lauf die Farbe. Diese Aufstellungen sind in der Reihenfolge hinterlegt, in der die echte Saison geendet hat: Muss ein Feld gekürzt werden, fallen die Fahrer heraus, die in jenem Jahr am schlechtesten platziert waren. Die Teamnamen sind die, die Automobilista 2 für diese Autos verwendet, nicht die Marken aus der Wirklichkeit.

**Die Generation, die mit dir groß wird.** Ein Jahrgang erfundener Fahrer beginnt im selben Jahr wie du im Kart und steigt so weit auf, wie es die eigene Grenze zulässt. Manche kommen mit dir ganz nach oben, andere bleiben in den unteren Pokalen hängen und verschwinden. Vier von ihnen folgen dir von Serie zu Serie und schreiben dir in deine **Posteingang**: Lucia Vega, Kenji Mori, Thiago Rocha und Amara Diallo. Lucia fährt nur moderne Serien, eine Saison in einer vergangenen Epoche stellt sie dir also nicht vor die Nase. Ihr Talent ist angeboren und wächst nicht mit den Jahren — was wächst, ist ihr Bekanntheitsgrad. Sie altern und treten mit dir zusammen zurück.

**Fahrer, die die Welt erfindet.** Durch Rücktritte und Beförderungen frei gewordene Cockpits werden von unten mit Rookies zwischen achtzehn und sechsundzwanzig besetzt. Ihre Namen werden aus echten Vor- und Nachnamen derselben Nationalität wie die Leute kombiniert, die diese Serie schon fahren, eine brasilianische Serie bringt also brasilianische Rookies hervor und keinen Namen aus der Lostrommel.

Du kannst dir das ganze Ensemble ansehen, ohne irgendetwas zu starten. **Paddock** zeigt, wer wo und bis wann fährt und welche Cockpits offen sind. **Zeiten** führt für jedes gefahrene Rennen das komplette Feld mit Rundenzeiten. **Meisterschaften** hat die Tabelle. **Profil** zeigt deine engsten Rivalen samt Direktvergleich und die Weltrangliste.

## Namen, Flaggen und Nummern

Jeder Fahrer geht mit einem Namen und einem Ländercode ins Spiel. Automobilista 2 wirft einen Code, den es nicht kennt, kommentarlos weg, und der Fahrer fährt dann unter der falschen Flagge. Deshalb wird jedes Land geprüft, bevor ein Feld geschrieben wird, und die gängigen abweichenden Schreibweisen eines Landes werden in den Code übersetzt, den das Spiel versteht.

Das Rating neben dem Namen eines Rivalen im **Profil** und in der Weltrangliste hat dieselbe Skala wie deines, das **RATING** oben rechts. KI-Fahrer brauchen auch dieselben Rennlizenzen wie du, ein Team kann ein Cockpit also nicht mit irgendwem besetzen: siehe [Superlizenzen](DE-Superlicenses).

Zeigt dir die App irgendwo einen Code, wo ein Name stehen müsste, dann ist das ein Fahrer, den die Welt erfunden hat, um ein leeres Cockpit zu füllen, und der Name konnte nicht gebildet werden. Solche Fahrer gibt es erst ab deiner zweiten Saison, sobald die ersten Rücktritte einsetzen — deshalb sieht das in Saison eins niemand. Es lohnt sich, das zu melden: siehe [Einen Fehler melden](DE-Reporting-A-Bug).

## Wie viele Autos

Jede Klasse fährt in der Größe der Meisterschaft, die sie darstellt, und eine einzige Zahl entscheidet darüber: Die Startplätze, die das Rennen anfordert, und die Fahrer, die in die Feld-Datei geschrieben werden, sind immer gleich viele. Das ist wichtiger, als es klingt. Zu wenige Namen, und das Spiel füllt den Rest des Feldes mit seiner eigenen Generik-KI auf. Zu viele, und das Spiel sucht sich von Lauf zu Lauf unterschiedlich aus, welche von unseren fahren dürfen — die Meisterschaft würde dann nicht die ganze Saison über von denselben Leuten bestritten.

Zwei Dinge drücken diese Zahl nach unten. Eine Klasse kann nicht mehr Autos aufbieten, als sie Lackierungen hat — du kannst kein Auto an den Start bringen, das niemand lackiert hat —, und sie kann nicht mehr aufbieten, als Leute da sind, die darin Platz nehmen. Eine Klasse mit riesiger Meisterschaft kann deshalb trotzdem ein kleineres Feld stellen.

Der Bildschirm vor dem Rennen sagt dir die Antwort, bevor du hinausfährst: **Grid** und die Zahl, in derselben Zeile wie der Streckenname. Jede Rennkarte in **Rennen** trägt sie ebenfalls.

**Einstellungen** → **Leistung** → **Max. Autos auf der Strecke** gehört dir, und es ist eine Einstellung über deinen PC, nicht über den Rennsport: **Kein Limit**, 32, 24, 20 oder 16. *Größere Felder werden auf diese Zahl gekürzt. Kleinere bleiben unangetastet, und an einem Multiclass-Wochenende teilen sich die Klassen das Limit.* Sie greift beim nächsten Start — nach einer Änderung wird der Hinweis bernsteinfarben, sagt genau das und fordert dich auf, das Spiel neu zu starten, falls es gerade läuft.

Ein Mehrklassenwochenende zählt als eine Veranstaltung und nicht als mehrere gestapelte Meisterschaften: Die Gesamtzahl gehört der Veranstaltung und wird gleichmäßig auf die anwesenden Klassen aufgeteilt, wobei die Klasse mit den wenigsten möglichen Autos den Anteil aller deckelt. Bei nur einer Handvoll Plätzen pro Klasse in einer Veranstaltung mit vier Klassen ist eben nicht jeder Stammfahrer in jedem Rennen dabei. So ist Langstreckensport.

Ein Startplatz gehört dir. Wenn du bei einem Team unterschreibst, übernimmst du eines seiner Autos, der bisherige Fahrer fährt es also nicht mehr: Deine Lackierung wird gegen eine freie getauscht, damit das Feld voll bleibt. Ist keine frei, bleibt alles, wie es war, denn ein leerer Platz wird von einem Generik-KI-Auto besetzt, und das ist schlimmer.

## Wie schnell sie sind

Zwei getrennte Dinge bestimmen die Form eines Feldes. Die Klasse bestimmt, wie breit es ist; die Fahrer bestimmen die Reihenfolge darin.

Jede Klasse hat ihre eigene Streuung — wie viel langsamer das letzte Auto fährt als das erste. Eine Anfänger-Markenpokalschule kommt weit auseinandergezogen an, ein Profifeld Stoßstange an Stoßstange. Das Feld wird nach Platzierung über dieses Fenster verteilt: das Ass ganz oben, das Mittelfeld auf dem tatsächlichen Mittelwert der Klasse, das Schlusslicht auf dem Klassenboden. Der Zustand deiner Welt entscheidet, wer wo sitzt, niemals, wie langsam das Feld wird — ein Anfängerfeld liefert also im fünften Saisonjahr denselben Kampf wie am ersten Tag.

Das Auto zählt ebenfalls, und das Auto gehört dem Team, nicht dem Fahrer. Beide Autos eines Teams haben exakt dasselbe Material, es gibt also nicht den Fall, dass dein Teamkollege das bessere bekommt, und ein durchschnittlicher Fahrer in starkem Material kommt vor einem besseren in schwachem Material ins Ziel. In einer Markenpokalserie — Carrera Cup, die Caterhams, ARC Camaro — ist dieser Unterschied per Definition null: Alle Autos sind identisch, und nur der Fahrer trennt sie. In einer Epoche freier Konstrukteure ist die Streuung enorm, und gute und schlechte Autos teilen sich dasselbe Feld. Die Zuverlässigkeit liegt auf derselben Achse: Wie oft du einen Ausfall siehst, hängt davon ab, was das Feld fährt.

Über allem sitzt die Schwierigkeitszahl, und sie ist die eine, die alles auf einmal bewegt: Hebst du sie an, wird das ganze Feld schneller und rückt zusammen; senkst du sie, zieht sich dasselbe Feld auseinander. Diese Zahl lebt unter **Einstellungen** → **Schwierigkeit** — siehe [Schwierigkeit und adaptive KI](DE-Difficulty-And-Adaptive-AI).

## Wie sie Rennen fahren

Gegner sind nicht ein Fahrer, das Feld hinunter kopiert. Jeder bringt seine eigene Aggressivität, sein Verteidigungsverhalten, seine Konstanz, seine Fehlerquote, seine Starts, sein Regentempo, seinen Reifenumgang, sein Spritziel und die Runde mit, in der er auf Regenreifen wechselt. Genau dieses letzte Paar verhindert, dass das ganze Feld in derselben Runde an die Box kommt und in derselben Runde auf Regenreifen umsteigt.

**Einstellungen** → **KI-Aggressivität** — *Wie hart Rivalen angreifen und verteidigen* — bietet **Auto**, **Niedrig**, **Mittel**, **Hoch** und **Max**, und der eigene Hinweis lautet *Automatisch skaliert die Aggressivität mit deiner Karrierephase (je höher du aufsteigst, desto härter wird es). Ein fester Wert gilt für jedes Rennen; Superlizenz-Tests laufen immer auf Maximum.*

Was dieser Regler tut, sollte man verstehen, denn er führt viele in die Irre. Es ist die globale Aggressivität des Spiels, und das Spiel benutzt sie, um die Aggressivität jedes einzelnen Fahrers neu abzubilden — nicht, um das Angreifen abzuschalten. Oberhalb von **Mittel** ebnet diese Neuabbildung alle ein: Bei **Max** ist am Ende jeder Gegner gleich aggressiv, und der ins Feld geschriebene Charakter existiert nicht mehr. **Mittel** ist die einzige Einstellung, die die volle Bandbreite erhält, und genau deshalb geht **Auto** nie darüber hinaus.

Darunter gilt: Kein Gegner wird mit null Aggressivität geschrieben, und das mit Absicht. Ein Feld, das nie angreift, ist eine Prozession, und zaghaftes Angreifen zusammen mit sturem Verteidigen ist exakt die Kombination, die ein Rennen unüberholbar macht. **Niedrig** kauft dir also ein ruhigeres Feld, kein passives, und irgendwer kommt trotzdem innen vorbei.

Auch Angriffe aus der Distanz entstehen aus Fehlern, und die sind ein eigener Regler, den die App für dich setzt: am höchsten in den unteren Kategorien, eine Stufe darunter auf Eliteniveau. Das ist Absicht — ein Gegner, der nie ein Rad blockiert, fährt kein Rennen. Was du in den Menüs von Automobilista 2 selbst einstellst, überlebt nicht, weil das Rennen beim Start neu aufgebaut wird. Willst du lieber deine eigenen Werte behalten, stell die Zeile **KI-Schwierigkeit** unter **Einstellungen** → **Rennkonfiguration** → **Automatisch oder Übernommen** auf **Übernommen**: *Automatisch: Können, Aggressivität und Fehler kommen von deiner Schwierigkeit oben. Übernommen: Es gilt die KI-Stärke, die du im Spiel eingestellt hast. Superlizenz-Tests erzwingen weiterhin maximale KI.*

Blaue Flaggen richten sich nach dem Auto. Formelwagen lassen ein überrundendes Auto früher vorbei als geschlossene Autos. An einem Mehrklassenwochenende macht die langsamere Klasse überhaupt nicht Platz: Sie hält ihre Linie. Wenn die schnelle Klasse ständig ankommt, landet eine langsamere Klasse, die jedes Mal zur Seite springt, irgendwann allein im Kies.

## Sprit, Reifen und Boxenstopps für die KI

Die KI lebt unter denselben Verschleiß- und Verbrauchsmultiplikatoren wie du. **Einstellungen** → **Rennkonfiguration** enthält **Automatische Rennmultiplikatoren** — *Skaliert Reifenverschleiß und Kraftstoffverbrauch nach Renndistanz*. Das hebt **Reifenverschleiß** und **Kraftstoffverbrauch** in kürzeren Rennen an, damit Strategie noch etwas bedeutet, und setzt deine globale Einstellung nach jedem Rennen zurück.

Nachtanken ist nur dort verboten, wo es das echte Reglement verboten hat. Der Grund ist nüchtern: Ein Tankverbot ist eine harte Regel, die auch die KI bindet, und ein Gegner, dem der Sprit ausgeht, bleibt schlicht auf der Strecke stehen. Überall sonst ist es erlaubt, was niemanden zu einem Stopp zwingt — in einem Sprint ohne Pflichtstopp kommt trotzdem niemand an die Box. Ob es einen Pflichtstopp gibt, wie viele Reifen gewechselt werden müssen und wie hoch das Boxenlimit ist, ergibt sich aus der Serie und aus dem Format des Laufs: Ein Langstreckenlauf fügt den Stopp immer hinzu und erlaubt das Nachtanken, ein Sprint lässt den Pflichtstopp weg. Der Bildschirm vor dem Rennen listet auf, was gilt, bevor du hinausfährst — siehe [Wetter und Rennformat](DE-Weather-And-Race-Format).

## Deine eigenen Custom-AI-Dateien

Hattest du bereits Dateien in `UserData\CustomAIDrivers`, zerstört die App sie nicht. Beim ersten Zugriff auf einen Platz legt sie deine Datei beiseite und bewahrt sie auf; danach überschreibt sie nur noch ihre eigenen. Ein Platz, der leer war, wird als unserer markiert, damit eine von uns geschriebene Datei sich nie als dein Original ausgeben kann. Lässt sich die Sicherung nicht anlegen, wird für diese Klasse gar nichts geschrieben — eine Klasse ohne unser Feld ist besser als du ohne deine Datei.

**Originale wiederherstellen** macht das rückgängig. Der Punkt sitzt in der Fußzeile des **Spielen**-Bildschirms, neben dem Schalter **Wenig RAM (experimentell)**. Fahre mit der Maus darüber, und der Tooltip sagt genau, was passiert: *Der Karriere-Mod schreibt seine eigenen KI-Aufstellungen nach UserData\CustomAIDrivers und sichert dabei jede Datei, die du schon hattest. Das stellt deine Originale wieder her und entfernt die Dateien des Mods. Schließe zuerst AMS2; der Mod schreibt seine Aufstellungen beim nächsten Spielstart neu.*

Es braucht zwei Klicks: die Schaltfläche, dann **Ja, wiederherstellen**. Automobilista 2 muss geschlossen sein. Bei laufendem Spiel bekommst du *Schließe zuerst Automobilista 2 — seine Dateien werden benutzt, solange das Spiel läuft*, und es wird nichts angerührt; und wenn die App nicht feststellen kann, ob das Spiel läuft, verweigert sie genauso, statt zu raten. Geht es durch, meldet sie, wie viele deiner Dateien zurückgekommen und wie viele von unseren entfernt wurden.

Zwei Dinge daran überraschen. Es hält nur bis zum nächsten Start: **Spielen** schreibt die Felder wieder, denn genau das heißt es, dein Rennen aufzubauen. Und es rührt nur Plätze an, die unsere Markierung tragen — eine Datei in diesem Ordner, die wir nie geschrieben haben, wird nie gelöscht. Um die Felder endgültig loszuwerden, deinstalliere: siehe [Aktualisieren und deinstallieren](DE-Updating-And-Uninstalling).

Ein Lackierungspaket, das zusätzlich KI-Fahrer mitbringt, wird genauso behandelt. Installiere es über **Skins**, und es gehen nur die Skins hinein: *Dieses Paket bringt auch KI-Fahrer mit — es werden nur die Skins installiert; deine Karriere verwaltet die Fahrer.*

## Wenn das Spiel das Feld stillschweigend wegwirft

Automobilista 2 hängt jeden Fahrer über den Namen der Lackierung an ein Auto. Passt dieser Name zu keiner tatsächlich installierten Lackierung, verwirft das Spiel den kompletten Eintrag für dieses Auto und setzt einen eigenen Fahrer mit Standardwerten hinein. Es gibt keine Fehlermeldung und keine Warnung: Das Rennen läuft, und alles, was du merkst, ist, dass sich die KI seltsam anfühlt.

Es gibt zwei Ursachen, und sie brauchen unterschiedliche Lösungen.

| Was passiert ist | Was zu tun ist |
|---|---|
| Ein Lackierungspaket hat die Lackierungen umbenannt, auf die das Feld zeigt | Das Paket entfernen oder deaktivieren, dann erneut aus der App starten und Automobilista 2 neu starten |
| Die Strecke fährt ein anderes Aero-Kit, die Klasse heißt dort also anders | Das Feld wird für jede uns bekannte Aero-Variante geschrieben; passiert es trotzdem, melde den Klassennamen, damit die Variante ergänzt werden kann |

Der zweite Fall ist der Grund, warum Strecken mit wenig Abtrieb wie Monza und Le Mans und die Ovale früher mit generischem Feld gefahren sind: Das Auto wechselt die Karosserievariante, das Spiel sucht das Feld unter diesem anderen Namen, findet nichts und fällt auf seine eigenen Fahrer zurück.

Der Mod gleicht das tatsächliche Feld auf der Strecke in jedem Rennen mit dem ab, was er geschrieben hat. Er braucht mindestens vier beurteilbare Autos — deines und das Safety Car zählen nicht — und beschwert sich erst, wenn weniger als die Hälfte davon unsere sind; ein knappes Feld oder ein einzelner Ausreißer versetzt dich also nicht in Panik. Beschwert er sich, schreibt er in das Support-Protokoll, welche der beiden Ursachen vorliegt, die Namen der eingedrungenen Fahrer und die Lösung. Unter **Einstellungen** → **Support** → **Aktivitätsprotokoll** liegt die Schaltfläche **Log ansehen**, die den Protokollordner öffnet.

## Wenn etwas nicht stimmt

- **„Derselbe Fahrer steht zweimal im Feld"** – in einer Karriereklasse taucht jede Person genau einmal auf, und an einem Mehrklassenwochenende wird jemand, der schon in einer schnelleren Klasse fährt, in der langsameren weggelassen. Die Wertung zählt einen Fahrer pro Lauf einmal, mit seinem besten Ergebnis, egal wie oft ein Feld ihn aufführt. Eine Klasse, die die Karriere nie fährt, hat kein Meisterschaftsfeld hinter sich: Ihr Feld wiederholt ein kurzes Ensemble über die Lackierungen und hängt eine Zahl an, damit die Namen eindeutig bleiben — daher der Doppelgänger mit einer Zahl dahinter.
- **„Die Namen im Rennen sind nicht die, die die App zeigt"** – das Spiel fährt das Feld, das es beim Start gelesen hat. Starte Automobilista 2 aus der App neu. Sind die Namen auf der Strecke die spieleigenen Fahrer statt unsere, wurde das Feld weggeworfen: siehe die Tabelle oben.
- **„Ein Gegner erscheint als Code statt als Name"** – das ist ein Fahrer, den die Welt erfunden hat, um ein durch einen Rücktritt frei gewordenes Cockpit zu füllen, er taucht also ab deiner zweiten Saison auf. Sein Name konnte nicht gebildet werden. Melde es mit Saison und Serie.
- **„Die App hat ein Feld angekündigt und ein anderes ist aufgetaucht"** – prüfe in dieser Reihenfolge: ob das Spiel seit deiner letzten Unterschrift neu gestartet wurde, ob **Max. Autos auf der Strecke** seit dem letzten Start geändert wurde und ob es eine Klasse ist, in der das Spiel unsere Fahrer durch eigene ersetzt hat.
- **„Die Aggressivität steht auf Low und sie stechen mich trotzdem ab"** – **Niedrig** bildet neu ab, wie hart das Feld angreift; es schaltet das Angreifen nicht ab, und kein Gegner wird passiv geschrieben. Fehler sind ein eigener Regler und in den unteren Kategorien mit Absicht am höchsten. Willst du stattdessen deine eigenen Werte, stell die Zeile **KI-Schwierigkeit** unter **Einstellungen** → **Rennkonfiguration** → **Automatisch oder Übernommen** auf **Übernommen**.
- **„Jeder Gegner greift gleich an"** – **KI-Aggressivität** steht auf **Hoch** oder **Max**. Oberhalb von **Mittel** ebnet das Spiel den Charakter der einzelnen Fahrer ein.
- **„Restore originals läuft nicht"** – Automobilista 2 muss vollständig geschlossen sein, und die Schaltfläche fragt zweimal nach. Sagt sie, das Spiel laufe, obwohl du das Gegenteil glaubst, schließe es über Steam und versuch es erneut.
- **„Ich habe meine Dateien wiederhergestellt und die Felder des Mods sind zurück"** – **Spielen** schreibt sie wieder. Das ist die Wiederherstellung, wie sie gedacht ist; dauerhaft entfernt sie nur die Deinstallation.
- **„KI-Autos bleiben ohne Sprit auf der Strecke stehen"** – dafür gibt es zwei Gründe. Ein Tankverbot bindet auch die KI, und es sollte nur in Serien existieren, in denen das echte Reglement das Nachtanken verboten hat; überall sonst melde die Serie. Prüfe andernfalls **Kraftstoffverbrauch** in den **Options** → **Gameplay** von Automobilista 2: Ein hoher Multiplikator, der aus einer anderen Sitzung stehen geblieben ist, leert jeden Tank, auch deinen.
- **„Das ganze Feld kommt in derselben Runde an die Box"** – das sollte nicht passieren. Spritziel und der Wechsel auf Regenreifen sind pro Fahrer festgelegt. Melde die Klasse.

## Siehe auch

- [Schwierigkeit und adaptive KI](DE-Difficulty-And-Adaptive-AI)
- [Die lebende Welt](DE-The-Living-World)
- [Paddock](DE-Paddock)
- [Rennzeiten](DE-Times)
- [Lackierungen und Skin-Packs](DE-Skins-And-Liveries)
- [DLC und fehlende Inhalte](DE-DLC-And-Missing-Content)
- [Wetter und Rennformat](DE-Weather-And-Race-Format)
- [Settings](DE-Settings)
- [Aktualisieren und deinstallieren](DE-Updating-And-Uninstalling)
- [Fehlersuche](DE-Troubleshooting)
- [Glossar](DE-Glossary)

---

[English](Rivals-And-Grids) · [Español](ES-Rivals-And-Grids) · [Português](PT-Rivals-And-Grids) · [Italiano](IT-Rivals-And-Grids) · **Deutsch** · [Français](FR-Rivals-And-Grids) · [Русский](RU-Rivals-And-Grids) · [한국어](KO-Rivals-And-Grids)

_Zero to Apex 0.8.3 - page reviewed 2026-12-22._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
