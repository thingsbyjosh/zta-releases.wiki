# Settings

Der Bildschirm hinter dem Zahnrad: wie schwer die KI ist, was in jedes Rennen geschrieben wird, welche Karrieren es gibt und alles, was die App über deinen PC gemerkt hat.

## Wie du hinkommst

**Einstellungen** ist das Zahnrad neben deinen Credits, kein Reiter in der Reihe, und es existiert nur, solange die App mit Automobilista 2 verbunden ist. Vorher gibt es nur den Bildschirm Spielen, eine Steuerung, die du nicht findest, liegt also vielleicht einfach einen Bildschirm zurück — siehe [Die Verbindung mit AMS2](DE-Linking-With-AMS2).

Der Bildschirm ist eine einzige lange Spalte zum Scrollen, überschrieben mit **Einstellungen**, darüber der Kicker **Schwierigkeit** und die Zeile *Sets the overall challenge*. Eine Speichern-Schaltfläche gibt es nirgends: Jede Schaltfläche schreibt in dem Moment, in dem du sie drückst.

## Die Blöcke, der Reihe nach

| Block | Worüber er entscheidet | Gehört zu |
|---|---|---|
| **Schwierigkeit** | Die KI-Stärke, mit der deine Rennen laufen | der Karriere |
| **KI-Aggressivität** | Wie hart Rivalen angreifen und verteidigen | der Karriere |
| **Rennkonfiguration** | Was der Mod für jedes Rennen in Custom Race schreibt | der Karriere |
| **Renndaten teilen** | Ob deine Rennergebnisse deinen PC verlassen | der Karriere |
| **App-Einstellungen** | Fokus, Startmodus, Startargumente, Oberflächengröße, Simulation, Tutorial | die Installation |
| **Fahrerprofil** | Name, Geschlecht, Nationalität, Geburtsdatum | der Karriere |
| **Profil** | Deine drei Karrieren | — |
| **Inhalte & DLC** | Welche Pakete der Mod behandelt, als besäßest du sie | der Installation |
| **Controller / Lenkrad** | Die App ohne Maus bedienen | der Installation |
| **Leistung** | **Max. Autos auf der Strecke** | der Installation |
| **Spiel-Assets** | Autofotos und Streckenkarten | der Installation |
| **Support** | **Log ansehen** | — |
| **Updates** | Deine Version und die Installation der nächsten | — |
| **Konto** | Deine Patreon-Verknüpfung | der Installation |

Alles, was zur *Karriere* gehört, steckt im Spielstand, deine drei Karrieren können also jeweils eigene Werte haben. Alles, was zur *Installation* gehört, teilen sich alle und überlebt das Löschen jeder einzelnen Karriere. [Wo dein Speicherstand liegt](DE-Where-Your-Save-Lives) zeigt, in welcher Datei was landet.

Zwei Blöcke können ganz fehlen: **Renndaten teilen** und **Inhalte & DLC** erscheinen nur, wenn der im Spiel laufende Mod so neu ist wie die App. Hast du die App aktualisiert, während AMS2 noch einen älteren Build geladen hat, schließ das Spiel und starte es erneut.

## Difficulty

Sechs Karten – **Easy**, **Mittel**, **Hard**, **Extreme**, **Adaptive** und **Fixed** – und du wählst eine. Die ausgewählte Karte klappt aus, was sie braucht: **Adaptive** bekommt ein **Manual trim** mit Minus- und Plus-Schaltflächen sowie einen Link **Mehr anzeigen**, **Fixed** bekommt einen Schieberegler. Beide zeigen die KI-Zahl groß neben einem `/ 120`.

Fährst du auf **Adaptive** über diese Zahl, öffnet sich **NACH KATEGORIE**, eine Zeile je Kategorie. **Mehr anzeigen** öffnet **Schwierigkeit nach Kategorie**, ein seitliches Feld mit der Skala von 70 bis 120, einem Vorhängeschloss in jeder Zeile und einem Schalter **Alle sperren** oben. Escape oder ein Klick daneben schließt es.

Der ganze Block ist [Schwierigkeit und adaptive KI](DE-Difficulty-And-Adaptive-AI): welcher Modus wo landet, was ein Rennen dem adaptiven Modus beibringt und was ein Schloss einfriert und was nicht.

Die Kartenbeschreibungen erwähnen Hilfen, Schaden und Strafen. Ignorier diesen Teil: Der Mod schreibt sie nie, in keinem Modus. Sie bleiben genau dort, wo du sie in den Optionen von AMS2 eingestellt hast.

## AI aggression

Fünf Schaltflächen: **Auto**, **Niedrig**, **Mittel**, **Hoch** und **Max**, unter der Zeile *Wie hart Rivalen angreifen und verteidigen*.

**Auto** geht nie über **Mittel** hinaus, auf keiner Stufe der Leiter, und das ist Absicht: Oberhalb von **Mittel** ersetzt das Spiel den eigenen Charakter jedes Rivalen durch einen einzigen Wert für das ganze Feld, und das Feld verhält sich nicht mehr wie eine Ansammlung von Individuen. Superlizenz-Tests sind die Ausnahme, und die App sagt es – *gate qualifiers always run at maximum*. Die Begründung steht in [Schwierigkeit und adaptive KI](DE-Difficulty-And-Adaptive-AI).

## Race setup

Eine einzelne Zeile mit einer Schaltfläche **Öffnen**, die den Bildschirm übernimmt. Darin liegen vier Blöcke: **Automatisch oder Übernommen** Feld für Feld (**Startzeit**, **Zeitverlauf**, **Startart**, **Boxenregeln**, **KI-Schwierigkeit**, **Training & Qualifying**), **Automatische Rennmultiplikatoren** für Reifenverschleiß und Spritverbrauch, **Safety-Car / Full Course Yellow** als **An**, **Aus** oder **Übernommen**, und **Wetter** mit seiner **Wetterquelle** und dem Bildraster der Wetterlagen, die du zulässt. **← SETTINGS** oben links bringt dich zurück.

Alles darin behandelt [Wetter und Rennformat](DE-Weather-And-Race-Format). Die Zeile, die man mitnehmen sollte, ist der Hinweis unter dem ersten Block: *Gilt für Kalenderrennen. Das Einstufungsrennen, Vertragsproben und Sonderevents verwenden immer ihre eigene Konfiguration. „Inherited“ heißt, dass das Spiel behält, worauf dieses Feld zuletzt in Custom Race stand.*

### Karrieretempo

Unter der Zeile **Rennkonfiguration** sitzt **Karrieretempo**: **Leicht**, **Normal** oder **Schwer**, mit Prozentwert. Du wählst es beim Erstellen der Karriere und kannst es hier jederzeit ändern; es gilt ab deinem nächsten Ergebnis.

Was es tut, steht daneben: *Skaliert Geld, REP und XP, die du verdienst. Du kannst es jederzeit in den Einstellungen ändern; bereits Verdientes bleibt, wie es ist. Die KI auf der Strecke ändert es nicht: Die stellt sich selbst auf deine Pace ein.*

Das REP in diesem Satz sind deine Reputationspunkte, in den **Ergebnissen** gezeigt. Die vierstellige Zahl unter deinem Namen mit der Aufschrift **RATING** ist etwas anderes. [Glossar](DE-Glossary) erklärt beide.

## Share race data

Zwei Schaltflächen, **An** und **Aus**, in der Zeile **Renndaten senden**: *Klasse, Strecke, Starteinstellungen, Ergebnis und Rundenzeiten jedes Rennens. Niemals dein Name oder irgendetwas über deinen PC.*

Es ist dieselbe Frage, die die App einmal gestellt hat, vor deinem ersten **Spielen**. Hier änderst du diese Antwort. Schaltest du ab, werden Rennen, die auf eine Verbindung warteten, gelöscht statt gesendet; lässt du an, geht ein offline gefahrenes Rennen von selbst hinaus, sobald die Verbindung zurück ist.

## App preferences

Diese Zeilen werden zwischen Sitzungen gemerkt und von allen Karrieren geteilt. Mit **Startargumente** gibst du AMS2 beim Start durch die App eigene Argumente mit, zum Beispiel `-vrnomirror`; sie gelten für Starts am Flachbildschirm, VR und der Steam-Dialog ignorieren sie.

| Zeile | Optionen | Was sich ändert |
|---|---|---|
| **Automatischer Fokuswechsel** | **Automatisch** / **Manuell** | Ob AMS2 beim Rennstart nach vorn geholt wird und die App am Ende zurückkommt. Auf **Manuell** steuerst du die Fenster selbst über die Schaltflächen oben rechts. |
| **Erinnerung vor dem Rennen** | **An** / **Aus** | Das bernsteinfarbene Hände-weg-Feld, das herunterzählt, während der Mod durch die Menüs des Spiels läuft. Nur hier holst du es zurück, nachdem du auf dem Feld selbst *Nicht mehr anzeigen* angehakt hast. |
| **Spielstart-Modus** | **Flat** / **SteamVR** / **Oculus VR** / **In Steam wählen** | Wie **Spielen** das Spiel startet. Die beiden VR-Optionen sind als **Experimentell** markiert. Gilt nur, wenn die App AMS2 startet; läuft das Spiel bereits, verbindet **Spielen** sich nur damit. |
| **Oberflächengröße** | 90 % / 100 % / 110 % / 125 % / 150 % | Zoomt den Inhalt innerhalb desselben Fensters. Wirkt sofort. Strg + und Strg - tun dasselbe, und Strg 0 stellt auf 100 % zurück. |
| **Rennsimulation (Debug)** | **An** / **Aus** | Siehe unten. |
| **Oberflächen-Tutorial** | **Erneut anzeigen** | Spielt jede geführte Sprechblase auf jedem Bildschirm von vorn ab. Sie werden pro Installation gemerkt, eine neue Karriere spielt sie also nicht von selbst erneut ab. |

**SteamVR** und **Oculus VR** sind nicht zwei Namen für dieselbe Sache: Das eine startet den OpenVR-Modus des Spiels, das andere seinen nativen Meta-/Oculus-Modus, und was zu dir passt, hängt davon ab, wie dein Headset angebunden ist. **In Steam wählen** öffnet die Startauswahl von Steam, der einzige Weg zum OpenXR-Eintrag des Spiels. Das Feld im Headset, seine Größe, sein Abstand und seine Bestätigungstaste stehen nicht hier – sie liegen neben der Schaltfläche **Spielen**. Siehe [Im VR spielen](DE-Playing-In-VR).

### Race simulation (debug)

Das ist der Schalter hinter Ergebnissen, die du nicht gefahren bist.

Ist er an, startet **Rennen** nichts im Spiel. Der Mod erfindet das Ergebnis in wenigen Sekunden – fast immer ein Sieg oder ein Podium, gelegentlich Mittelfeld, Schlusslicht oder Ausfall – und verrechnet es auf dem normalen Weg, sodass Geld, REP, XP, Meisterschaftspunkte, Tabellenstand und der Eintrag in **Zeiten** genauso in deine Karriere geschrieben werden wie bei einem echten Rennen. Die Beschreibung der Zeile sagt es selbst: *das Rennen wird nicht im Spiel gestartet: Der Mod erfindet das Ergebnis in wenigen Sekunden (fast immer ein Podium, ein Ausfall ist möglich), damit du den Karrierefortschritt testen kannst.*

Drei Dinge auf dem Bildschirm zeigen an, dass er läuft, und zwar genau deshalb, damit niemand unbemerkt eine ganze Saison so spielt:

- Die Zeile selbst wird bernsteinfarben, samt Titel.
- Ein bernsteinfarbener Chip **SIM** sitzt in der oberen Leiste, links von deinen Credits, auf jedem Bildschirm.
- Der Wartebildschirm nach dem Start sagt **Rennen wird simuliert…** – *Der Simulationsmodus ist an: Du musst nicht fahren. Das Ergebnis wird in wenigen Sekunden erzeugt.* – statt des üblichen, und die App tritt nicht beiseite, um dem Spiel den Bildschirm zu überlassen.

Der Modus existiert, um Karrierefortschritt zu testen, ohne pro Rennen eine Stunde zu verbrauchen. Er ist standardmäßig aus, und es ist derselbe Schalter wie die Schaltfläche **Race simulation: ON / OFF** auf dem Play-Bildschirm – schaltest du den einen aus, ist der andere aus. Die App merkt sich die Wahl und schiebt sie bei jedem Verbinden ans Spiel, weshalb eine Karriere, in der du ihn vor Wochen eingeschaltet hast, noch heute simuliert.

Ihn auszuschalten verhindert, dass das nächste Rennen erfunden wird. Es macht die bereits verrechneten nicht rückgängig: Die stehen im Spielstand wie jedes andere Ergebnis, und die Meisterschaft ringsherum hat sich mitbewegt. Willst du einen sauberen Lauf, leg ein neues Profil an.

## Driver profile

Eine Zeile und eine Schaltfläche **Profil bearbeiten**, die dieselbe Karte öffnet, die du beim Anlegen des Fahrers ausgefüllt hast: Name, Geschlecht, Nationalität, Geburtsdatum. Das Feld für die Nationalität ist ein Suchfeld und nimmt ein Länderkürzel oder den Namen auf Englisch oder Spanisch.

Das Bearbeiten richtet keinen Schaden an – *Deine Credits, dein Kalender und dein Karrierefortschritt bleiben unangetastet.* Ein Name, der bereits einem Fahrer im Feld gehört, wird abgewiesen, mit **Dieser Name gehört zu einem Fahrer im Feld. Wähle einen anderen.** Siehe [Deinen Fahrer anlegen](DE-Creating-Your-Driver).

## Profiles

Deine Karrieren, höchstens drei, mit dem Hinweis *Mehrere Karrieren gleichzeitig: Jedes Profil hat seinen eigenen Spielstand*.

Jede Zeile ist eine Karriere. Die, die du spielst, trägt einen Punkt und **AKTIV** und hat keine Schaltflächen; die übrigen bieten **Wechseln** und **Löschen**. Löschen braucht zwei Klicks: Der erste färbt die Schaltfläche rot und ändert sie zu **Für immer löschen?**, und erst der zweite löscht. Wartest du ein paar Sekunden, entschärft sie sich selbst, und das Scharfschalten einer anderen Zeile entschärft die erste. Rückgängig geht nichts.

Die gestrichelte Zeile unten legt eine an: ein Name, dann **Karriere** oder **Sandbox**, dann **Erstellen**.

- **Karriere** – *Reguläre Karriere: Du beginnst als Neuling mit dem vollständigen Einstieg.*
- **Sandbox** – *Sandkasten: alles von Anfang an freigeschaltet, plus 10.000.000 CR. Kein Einstufungsrennen.* Eine Sandkasten-Karriere trägt für den Rest ihres Lebens ein Abzeichen **SANDBOX** in ihrer Zeile.

Bei drei Karrieren wird die Schaltfläche **Erstellen** ausgegraut und die Zeile darunter bernsteinfarben: **Max 3 profiles — delete one to add another.**

Ein Wechsel oder eine Neuanlage schreibt die KI-Startfelder neu, deshalb erscheint ein bernsteinfarbenes Banner **AMS2 neu starten**: *Die Startfelder wurden für dieses Profil neu erzeugt. Starte AMS2 neu, um sie zu übernehmen.* Die Startfelder auf der Strecke sind die, die das Spiel beim Start gelesen hat; bis zum Neustart fährst du also gegen die Rivalen der vorherigen Karriere. **Verstanden** schließt das Banner. Das Löschen einer Karriere ruft es nicht hervor: Am Feld, gegen das du fährst, hat sich nichts geändert.

## Content & DLC

Eine Zeile mit einer Schaltfläche **Verwalten**, die eine Liste aller AMS2-Pakete öffnet, jedes markiert als **Streckenpaket**, **Fahrzeugpaket** oder **Fahrzeuge & Strecken**, und jedes mit drei Schaltflächen: **Auto**, **An** und **Aus**.

**Auto** folgt dem, was der Mod in deiner Installation findet, und die Zeile unter dem Paketnamen sagt dir das Ergebnis – **Erkannt** oder **Nicht erkannt**, dann **per Erkennung an** oder **per Erkennung aus**. **An** und **Aus** sind deine eigene Entscheidung und überstehen Spielaktualisierungen und erneute Erkennungen.

Ein Paket auf **Aus** lässt den ganzen Mod so tun, als besäßest du es nicht: Seine Autos verschwinden aus den Startfeldern, seine Serien sperren, und Läufe auf seinen Strecken werden auf eine Ersatzstrecke verlegt. Genau dafür ist es da – um zu prüfen, was ein Freund ohne dieses Paket sieht, oder um eine Ersetzung zu erzwingen, die dir lieber ist. Wie diese Ersetzungen im Kalender aussehen, behandelt [DLC und fehlende Inhalte](DE-DLC-And-Missing-Content).

Ein Paket, das dein Steam-Konto nicht hat, trägt ein bernsteinfarbenes **Nicht in deinem Steam-Konto**, und seine Schaltfläche **An** lässt sich nicht drücken: Der Mod fährt keine Inhalte, die das Konto nicht gekauft hat. **Aus** und **Auto** funktionieren daran weiterhin.

Hat der Mod die Kataloge des Spiels noch nicht gelesen, sagt es eine bernsteinfarbene Zeile: **Warte auf den Spielkatalog — starte AMS2 einmal, um deine Inhalte zu erkennen.** Der Besitzstand braucht nach dem Spielstart ein paar Sekunden, sieht die Liste direkt nach dem Start also falsch aus, schließ sie und drück erneut **Verwalten** – sie wird bei jedem Öffnen neu gelesen.

## Controller / wheel

Der Untertitel ist die Zusammenfassung: *Navigiere die App mit D-Pad oder Stick; A zum Auswählen, B zum Zurückgehen, LB/RB wechseln die Tabs.*

**Erkannte Geräte** listet, was die App tatsächlich sieht, eine Zeile je Gerät, mit Tasten- und Achsenzahl und der Live-Anzeige dessen, was du gerade drückst – **Button 3**, **Axis 9 (-0.71)**. Diese Live-Spalte ist die Diagnose: Bewegt sie sich, erreicht das Gerät die App.

Eine leere Liste heißt nicht, dass dein Controller kaputt ist, und die App sagt das auch: *Noch kein Gerät erkannt. Drück eine Taste an deinem Controller oder Lenkrad, während dieses Fenster im Vordergrund ist: Der Browser zeigt ein Gerät erst dann an.* Der Zähler oben rechts im Block liest sich bis dahin **Kein Controller** und danach **Controller verbunden**.

**Steuerung per Controller** **An** / **Aus** schaltet die Fokusnavigation frei. Schalt sie ein und wähl ein Gerät in der Liste aus, und darunter erscheinen acht belegbare Aktionen: **Up**, **Down**, **Left**, **Right**, **Auswählen / Bestätigen**, **Zurück**, **Vorheriger Tab**, **Nächster Tab**. Drück eine, und sie liest sich **Drück eine Taste…**, bis du an diesem Gerät etwas drückst; ein erneuter Klick auf dieselbe Zeile bricht ab. Das Steuerkreuz eines Lenkrads kommt als Achse an und wird akzeptiert.

Jedes Gerät behält seine eigene Belegung, und alle arbeiten gleichzeitig, ein Lenkrad und ein Gamepad am selben PC streiten sich also nicht darum, wer aktiv ist. Ein Gerät mit eigener Belegung wird in der Liste als **angepasst** markiert, und **Auf Standard zurücksetzen** setzt nur das gerade ausgewählte zurück.

Die Tastatur ist davon getrennt und immer aktiv, Schalter hin oder her: Die Pfeiltasten bewegen den Fokus, Enter aktiviert, Escape geht zurück, und Q und E wechseln die Reiter. Reiter sind bewusst nicht mit den Pfeiltasten erreichbar. Siehe [Ohne Maus navigieren](DE-Navigating-Without-A-Mouse).

## Performance

Eine einzige Einstellung: **Max. Autos auf der Strecke**, mit **Kein Limit**, **32**, **24**, **20** und **16**.

*Größere Startfelder werden auf diese Zahl gestutzt. Kleinere bleiben unangetastet, und ein Mehrklassenwochenende teilt das Limit unter seinen Klassen auf.* Es ist eine Einstellung zu deinem PC und nicht zu einer Karriere, alle drei Karrieren teilen sie sich also.

Sie greift nicht mitten im Flug. Das Kleingedruckte lautet **Gilt ab dem nächsten Spielstart**, und in dem Moment, in dem du sie änderst, wird die Zeile bernsteinfarben und benennt die Falle: **Neues Limit gespeichert. AMS2 liest es beim Start – ist das Spiel gerade offen, starte es neu, um mit diesem Limit zu fahren.** Wie das Feld bis zu dieser Zahl aufgefüllt wird, behandelt [Gegner und Startfelder](DE-Rivals-And-Grids).

## Game assets

Die Autofotos und Streckenkarten, die dir die App zeigt, werden beim ersten Start aus deiner eigenen AMS2-Installation erzeugt. **Neu generieren** lässt das erneut laufen: *Nach einem AMS2-Update erneut erzeugen, um neue Autos und Strecken aufzunehmen. Vorhandene Bilder bleiben erhalten; nur fehlende werden angelegt.*

**Mach das nach dem Update auf AMS2 1.7.0.** Ohne es erscheinen die Fotos der neuen Autos und Strecken nicht. Stammen deine Fotos und Spieldaten aus einer älteren AMS2-Version, erscheint ein fester Hinweis mit dem Knopf **Neu generieren** in der Zentrale und in den **Einstellungen**.

Während der Arbeit meldet es **Generating… 12/340** und endet mit einer Zählung neuer Bilder, gescheiterter und bereits vorhandener. Zwei Fehlschläge erklären sich selbst, statt einen Fehlercode auszugeben: Der Extraktionsschritt braucht die 64-Bit-.NET-Laufzeitumgebung und sagt, wo es sie gibt, falls sie fehlt; und er sagt dir, dass du neu installieren sollst, wenn das mitgelieferte Extraktionswerkzeug beschädigt oder von einem Virenscanner in Quarantäne gesteckt wurde.

## Support

**Aktivitätsprotokoll** und eine Schaltfläche **Log ansehen**, die `%LOCALAPPDATA%\ZeroToApex\logs` im Explorer öffnet. In diesem Ordner liegen die Dateien, die du an einen Problembericht hängst: Rennen, Käufe, Änderungen der Schwierigkeit, Aktionen der App und der genaue Pfad jedes Bildes, das nicht geladen werden konnte.

Der Knopf öffnet den Ordner, auch wenn noch nichts hineingeschrieben wurde. Derselbe Knopf **Log ansehen** liegt auf dem Bildschirm **Spielen**, für den Fall, dass sich AMS2 nicht verbindet und die **Einstellungen** nicht zu öffnen sind. [Einen Fehler melden](DE-Reporting-A-Bug) sagt, welche Datei was ist und was du schicken sollst.

## Updates

**Current version:** mit deiner Versionsnummer und eine Schaltfläche, die sich mit dem Zustand ändert.

| Was die Zeile sagt | Was die Schaltfläche ist |
|---|---|
| **Wird geprüft…** | **Nach Updates suchen**, deaktiviert |
| **Du bist aktuell** | **Nach Updates suchen** |
| **Version 0.8.3 verfügbar** | **Jetzt installieren** |
| **Downloading… 47%** | **Nach Updates suchen**, deaktiviert |
| **Neustart, um das Update anzuwenden…** | **Nach Updates suchen**, deaktiviert |
| **Update error:** mit dem Grund | **Nach Updates suchen** |

Steht ein Update bereit, öffnet sich darunter eine Zusammenfassung **Was ist neu** mit einer Überschrift je Änderung und einem Änderungszähler; **Details anzeigen** klappt den Absatz hinter jeder Überschrift auf, **Nur Überschriften** faltet ihn wieder zusammen. Es ist dieselbe Zusammenfassung, die die App dir beim Start zeigt. **Jetzt installieren** lädt herunter und startet die App neu, um es zu übernehmen. Siehe [Aktualisieren und deinstallieren](DE-Updating-And-Uninstalling).

## Account

Ob dein Patreon verknüpft ist, und die Schaltfläche, das zu ändern. Die Zeile lautet **Nicht verbunden**, **Warte auf Patreon im Browser…**, **Connected · Free** / **Supporter** / **Supporter Plus**, **Sitzung abgelaufen — neu verbinden** oder **Account error:** mit dem Grund in Rot.

**Patreon verbinden** öffnet Patreon in deinem Browser, und die Zeile wechselt in den Wartezustand, mit **Abbrechen** daneben. Nach dem Verbinden wird die Schaltfläche zu **Trennen**. Die Verknüpfung bleibt über Starts hinweg erhalten, das wird also einmal gefragt und nicht bei jedem Öffnen der App.

Bist du Unterstützer auf einer höheren Stufe, erkennt 0.8.3 das: **Trennen** und wieder verbinden, um die Stufe aufzufrischen. Die Stufe entscheidet, ob ein Unterstützer-Sonderevent spielbar oder nur ein gesperrter Teaser ist, und Verbinden oder Trennen schaltet es sofort frei oder sperrt es wieder, ohne App-Neustart. Eine abgelaufene Sitzung setzt dich von selbst auf **Free** zurück, und das Event sperrt sich damit wieder. Siehe [Special Events](DE-Special-Events).

## Was nicht in Settings steht

- **Die Sprache der Oberfläche.** Das ist der Flaggenknopf in der oberen Leiste, mit dreizehn Sprachen. Siehe [Bei deiner Sprache helfen](DE-Helping-With-Your-Language).
- **Das Feld im Headset** – ob es erscheint, wie groß, wie weit weg und welche Taste es anklickt. Das liegt neben der Schaltfläche **Spielen**, weil es dort wirksam wird.
- **Die Renndistanz.** Die wird pro Rennen gewählt, auf dem Vorstartbildschirm.
- **Hilfen, Schaden und Strafen.** Der Mod schreibt sie in keinem Schwierigkeitsmodus. Sie bleiben, wo du sie in den Optionen von AMS2 eingestellt hast.
- **Low RAM** und **Originale wiederherstellen**, die Schaltfläche, die dir deine eigenen KI-Fahrerdateien zurückgibt. Beide liegen auf dem Play-Bildschirm.

## Wenn etwas seltsam aussieht

- **„Ich gewinne alles, ohne zu fahren, und die Ergebnisse wirken erfunden“** – **Rennsimulation (Debug)** ist an. Achte auf den bernsteinfarbenen Chip **SIM** in der oberen Leiste, neben deinen Credits; der Schalter liegt in **Einstellungen** → **App-Einstellungen**, und eine Kopie davon auf dem Play-Bildschirm. Schalt ihn aus, und das nächste Rennen startet wirklich im Spiel. Die bereits erfundenen Ergebnisse bleiben im Spielstand.
- **„Jedes Rennen ist ein Podium, und ich fasse das Lenkrad nie an“** – derselbe Schalter. Der Wartebildschirm sagt **Rennen wird simuliert…**, statt dich zum Fahren aufzufordern; das ist der Hinweis, noch bevor das Ergebnis da ist.
- **„Ich finde Settings gar nicht“** – die Reiter erscheinen erst, wenn die App mit AMS2 verbunden ist. Davor gibt es nur den Play-Bildschirm.
- **„Share race data und Content & DLC stehen nicht auf dem Bildschirm“** – der im Spiel geladene Mod ist älter als die App. Schließ AMS2 und starte es erneut über **Spielen**.
- **„Mein Controller sagt No controller, funktioniert aber im Spiel“** – drück eine Taste daran, während das App-Fenster im Vordergrund ist. Vorher erscheint in **Erkannte Geräte** nichts.
- **„Die acht Tastenzeilen sind nicht da“** – **Steuerung per Controller** muss **An** sein, und in **Erkannte Geräte** muss ein Gerät ausgewählt sein: Die Zeilen gehören zum ausgewählten Gerät.
- **„Ich habe die Tasten neu belegt, und mein anderes Lenkrad hat seine Einstellungen verloren“** – hat es nicht. Belegungen gelten pro Gerät, und **Auf Standard zurücksetzen** rührt nur das in der Liste ausgewählte an.
- **„Ich habe Most cars on track gesetzt, und das Feld ist gleich groß“** – es greift beim nächsten Start. War AMS2 beim Ändern offen, schließ das Spiel und öffne es erneut.
- **„Ein DLC, das ich besitze, zeigt Not detected“** – prüf, ob es auf **Auto**, **An** oder **Aus** steht. Auf **Auto** sagt die Zeile unter dem Paket, was die Erkennung ergeben hat; setz es auf **An**, um sie zu überstimmen, und diese Wahl übersteht Spielaktualisierungen.
- **„Die On-Schaltfläche eines Pakets tut nichts“** – die Zeile sagt **Nicht in deinem Steam-Konto**. Der Mod aktiviert keine Inhalte, die das Konto nicht besitzt; **Aus** und **Auto** funktionieren weiterhin.
- **„Ich will das Karrieretempo ändern"** - mach es hier. Es gilt ab deinem nächsten Ergebnis.
- **„Ich habe das Profil gewechselt, und auf der Strecke sind die falschen Rivalen“** – starte AMS2 neu. Das bernsteinfarbene Banner **AMS2 neu starten** in **Profil** sagt genau das: Das Spiel hat die Startfelder beim Start gelesen.
- **„Ich habe versehentlich eine Karriere gelöscht“** – dafür sind zwei Klicks nötig, und es gibt kein Rückgängig. Zurück bringt sie nur eine Kopie ihres Ordners, die du selbst angelegt hast.
- **„Das Neuerzeugen der Bilder scheitert sofort“** – lies die Meldung. Eine fehlende 64-Bit-.NET-Laufzeitumgebung und ein beschädigtes Extraktionswerkzeug sagen beide, was los ist und was zu tun ist; alles andere landet im Protokoll.
## Siehe auch

- [Schwierigkeit und adaptive KI](DE-Difficulty-And-Adaptive-AI)
- [Wetter und Rennformat](DE-Weather-And-Race-Format)
- [Wo dein Speicherstand liegt](DE-Where-Your-Save-Lives)
- [DLC und fehlende Inhalte](DE-DLC-And-Missing-Content)
- [Gegner und Startfelder](DE-Rivals-And-Grids)
- [Ohne Maus navigieren](DE-Navigating-Without-A-Mouse)
- [Im VR spielen](DE-Playing-In-VR)
- [Special Events](DE-Special-Events)
- [Aktualisieren und deinstallieren](DE-Updating-And-Uninstalling)
- [Einen Fehler melden](DE-Reporting-A-Bug)
- [Glossar](DE-Glossary)
- [Fehlersuche](DE-Troubleshooting)

---

[English](Settings) · [Español](ES-Settings) · [Português](PT-Settings) · [Italiano](IT-Settings) · **Deutsch** · [Français](FR-Settings) · [Русский](RU-Settings) · [한국어](KO-Settings)

_Zero to Apex 0.8.3 - page reviewed 2026-12-22._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
