# Settings

Der letzte Reiter: wie stark die KI ist, was in jedes Rennen geschrieben wird, welche Karrieren es gibt und alles, was die App sich über deinen PC merkt.

## Wie du hinkommst

**Settings** (Einstellungen) ist der letzte Reiter, und die Reiter existieren überhaupt erst, wenn die App mit Automobilista 2 verbunden ist. Davor gibt es nur den Play-Bildschirm, ein Bedienelement, das du nicht findest, kann also schlicht einen Bildschirm zurückliegen – siehe [Die Verbindung mit AMS2](DE-Linking-With-AMS2).

Der Bildschirm ist eine einzige lange Spalte zum Scrollen, überschrieben mit **SETTINGS**, darüber der Kicker **Difficulty** und die Zeile *Sets the overall challenge*. Eine Speichern-Schaltfläche gibt es nirgends: Jede Schaltfläche schreibt in dem Moment, in dem du sie drückst.

## Die Blöcke, der Reihe nach

| Block | Worüber er entscheidet | Gehört zu |
|---|---|---|
| **Difficulty** | Die KI-Stärke, mit der deine Rennen laufen | der Karriere |
| **AI aggression** | Wie hart Rivalen angreifen und verteidigen | der Karriere |
| **Race setup** | Was der Mod für jedes Rennen in Custom Race schreibt | der Karriere |
| **Share race data** | Ob deine Rennergebnisse deinen PC verlassen | der Karriere |
| **App preferences** | Fokus, Startmodus, Oberflächengröße, Simulation, Tutorial | der Installation |
| **Driver profile** | Name, Geschlecht, Nationalität, Geburtsdatum | der Karriere |
| **Profiles** | Deine drei Karrieren | — |
| **Content & DLC** | Welche Pakete der Mod behandelt, als besäßest du sie | der Installation |
| **Controller / wheel** | Die App ohne Maus bedienen | der Installation |
| **Performance** | **Most cars on track** | der Installation |
| **Game assets** | Autofotos und Streckenkarten | der Installation |
| **Support** | **View log** | — |
| **Updates** | Deine Version und die Installation der nächsten | — |
| **Account** | Deine Patreon-Verknüpfung | der Installation |

Alles, was zur *Karriere* gehört, steckt im Spielstand, deine drei Karrieren können also jeweils eigene Werte haben. Alles, was zur *Installation* gehört, teilen sich alle und überlebt das Löschen jeder einzelnen Karriere. [Wo dein Speicherstand liegt](DE-Where-Your-Save-Lives) zeigt, in welcher Datei was landet.

Zwei Blöcke können ganz fehlen: **Share race data** und **Content & DLC** erscheinen nur, wenn der im Spiel laufende Mod so neu ist wie die App. Hast du die App aktualisiert, während AMS2 noch einen älteren Build geladen hat, schließ das Spiel und starte es erneut.

## Difficulty

Sechs Karten – **Easy**, **Medium**, **Hard**, **Extreme**, **Adaptive** und **Fixed** – und du wählst eine. Die ausgewählte Karte klappt aus, was sie braucht: **Adaptive** bekommt ein **Manual trim** mit Minus- und Plus-Schaltflächen sowie einen Link **See more**, **Fixed** bekommt einen Schieberegler. Beide zeigen die KI-Zahl groß neben einem `/ 120`.

Fährst du auf **Adaptive** über diese Zahl, öffnet sich **BY CATEGORY**, eine Zeile je Kategorie. **See more** öffnet **Difficulty by category**, ein seitliches Feld mit der Skala von 70 bis 120, einem Vorhängeschloss in jeder Zeile und einem Schalter **Lock all** oben. Escape oder ein Klick daneben schließt es.

Der ganze Block ist [Schwierigkeit und adaptive KI](DE-Difficulty-And-Adaptive-AI): welcher Modus wo landet, was ein Rennen dem adaptiven Modus beibringt und was ein Schloss einfriert und was nicht.

Die Kartenbeschreibungen erwähnen Hilfen, Schaden und Strafen. Ignorier diesen Teil: Der Mod schreibt sie nie, in keinem Modus. Sie bleiben genau dort, wo du sie in den Optionen von AMS2 eingestellt hast.

## AI aggression

Fünf Schaltflächen: **Auto**, **Low**, **Medium**, **High** und **Max**, unter der Zeile *How hard rivals attack and defend*.

**Auto** geht nie über **Medium** hinaus, auf keiner Stufe der Leiter, und das ist Absicht: Oberhalb von **Medium** ersetzt das Spiel den eigenen Charakter jedes Rivalen durch einen einzigen Wert für das ganze Feld, und das Feld verhält sich nicht mehr wie eine Ansammlung von Individuen. Superlizenz-Tests sind die Ausnahme, und die App sagt es – *gate qualifiers always run at maximum*. Die Begründung steht in [Schwierigkeit und adaptive KI](DE-Difficulty-And-Adaptive-AI).

## Race setup

Eine einzelne Zeile mit einer Schaltfläche **Open**, die den Bildschirm übernimmt. Darin liegen vier Blöcke: **Auto or Inherited** Feld für Feld (**Start time**, **Time progression**, **Start type**, **Pit rules**, **AI difficulty**, **Practice & qualifying**), **Auto race multipliers** für Reifenverschleiß und Spritverbrauch, **Safety car / Full Course Yellow** als **On**, **Off** oder **Inherited**, und **Weather** mit seiner **Weather source** und dem Bildraster der Wetterlagen, die du zulässt. **← SETTINGS** oben links bringt dich zurück.

Alles darin behandelt [Wetter und Rennformat](DE-Weather-And-Race-Format). Die Zeile, die man mitnehmen sollte, ist der Hinweis unter dem ersten Block: *Gilt für Kalenderrennen. Das Einstufungsrennen, Vertragsproben und Sonderevents verwenden immer ihre eigene Konfiguration. „Inherited“ heißt, dass das Spiel behält, worauf dieses Feld zuletzt in Custom Race stand.*

### Career pace lässt sich nur lesen

Unter der Zeile **Race setup** sitzt **Career pace**, das **Easy**, **Normal** oder **Hard** mit einem Prozentwert darunter zeigt. Es hat keine Schaltflächen. Du hast es beim Anlegen der Karriere gewählt, und es steht für deren ganzes Leben fest; ein anderes Tempo gibt es nur mit einem neuen Profil.

Was es tut, steht daneben: *Skaliert das Geld, die REP und die XP, die du verdienst, und ist für diese Karriere unveränderlich. Es ändert nichts an der KI auf der Strecke: Die stimmt sich auf dein Tempo ein.*

### Das REP in diesem Satz

Das REP dieser Zeile sind deine Reputationspunkte – der kleine Wert in **Market** unter **REPUTATION**.

Es ist **nicht** die vierstellige Zahl oben rechts in der App, die unter deinem Namen mit **REP** beschriftet ist. Diese Zahl ist dein **Rating**. Die Beschriftung sitzt an der falschen Stelle und wird korrigiert. Bis dahin: Lies die Ecke als dein Rating und **Market** für deine Reputationspunkte. [Glossar](DE-Glossary) stellt beide Zahlen nebeneinander und erklärt, warum ein Angebot, das „REP 1400“ verlangt, und ein Cockpit, das „REP 400“ verlangt, nach zwei verschiedenen Dingen fragen.

## Share race data

Zwei Schaltflächen, **On** und **Off**, in der Zeile **Send race data**: *Klasse, Strecke, Starteinstellungen, Ergebnis und Rundenzeiten jedes Rennens. Niemals dein Name oder irgendetwas über deinen PC.*

Es ist dieselbe Frage, die die App einmal gestellt hat, vor deinem ersten **Play**. Hier änderst du diese Antwort. Schaltest du ab, werden Rennen, die auf eine Verbindung warteten, gelöscht statt gesendet; lässt du an, geht ein offline gefahrenes Rennen von selbst hinaus, sobald die Verbindung zurück ist.

## App preferences

Sechs Zeilen, alle über Sitzungen hinweg gemerkt und von jeder Karriere geteilt.

| Zeile | Optionen | Was sich ändert |
|---|---|---|
| **Auto-switch focus** | **Automatic** / **Manual** | Ob AMS2 beim Rennstart nach vorn geholt wird und die App am Ende zurückkommt. Auf **Manual** steuerst du die Fenster selbst über die Schaltflächen oben rechts. |
| **Pre-race reminder** | **On** / **Off** | Das bernsteinfarbene Hände-weg-Feld, das herunterzählt, während der Mod durch die Menüs des Spiels läuft. Nur hier holst du es zurück, nachdem du auf dem Feld selbst *don't show this again* angehakt hast. |
| **Game launch mode** | **Flat** / **SteamVR** / **Oculus VR** / **Choose in Steam** | Wie **Play** das Spiel startet. Die beiden VR-Optionen sind als **Experimental** markiert. Gilt nur, wenn die App AMS2 startet; läuft das Spiel bereits, verbindet **Play** sich nur damit. |
| **Interface size** | 90 % / 100 % / 110 % / 125 % / 150 % | Zoomt den Inhalt innerhalb desselben Fensters. Wirkt sofort. Strg + und Strg - tun dasselbe, und Strg 0 stellt auf 100 % zurück. |
| **Race simulation (debug)** | **On** / **Off** | Siehe unten. |
| **Interface tutorial** | **Show again** | Spielt jede geführte Sprechblase auf jedem Bildschirm von vorn ab. Sie werden pro Installation gemerkt, eine neue Karriere spielt sie also nicht von selbst erneut ab. |

**SteamVR** und **Oculus VR** sind nicht zwei Namen für dieselbe Sache: Das eine startet den OpenVR-Modus des Spiels, das andere seinen nativen Meta-/Oculus-Modus, und was zu dir passt, hängt davon ab, wie dein Headset angebunden ist. **Choose in Steam** öffnet die Startauswahl von Steam, der einzige Weg zum OpenXR-Eintrag des Spiels. Das Feld im Headset, seine Größe, sein Abstand und seine Bestätigungstaste stehen nicht hier – sie liegen neben der Schaltfläche **Play**. Siehe [Im VR spielen](DE-Playing-In-VR).

### Race simulation (debug)

Das ist der Schalter hinter Ergebnissen, die du nicht gefahren bist.

Ist er an, startet **Race** nichts im Spiel. Der Mod erfindet das Ergebnis in wenigen Sekunden – fast immer ein Sieg oder ein Podium, gelegentlich Mittelfeld, Schlusslicht oder Ausfall – und verrechnet es auf dem normalen Weg, sodass Geld, REP, XP, Meisterschaftspunkte, Tabellenstand und der Eintrag in **Times** genauso in deine Karriere geschrieben werden wie bei einem echten Rennen. Die Beschreibung der Zeile sagt es selbst: *das Rennen wird nicht im Spiel gestartet: Der Mod erfindet das Ergebnis in wenigen Sekunden (fast immer ein Podium, ein Ausfall ist möglich), damit du den Karrierefortschritt testen kannst.*

Drei Dinge auf dem Bildschirm zeigen an, dass er läuft, und zwar genau deshalb, damit niemand unbemerkt eine ganze Saison so spielt:

- Die Zeile selbst wird bernsteinfarben, samt Titel.
- Ein bernsteinfarbener Chip **SIM** sitzt in der oberen Leiste, links von deinen Credits, auf jedem Bildschirm.
- Der Wartebildschirm nach dem Start sagt **Simulating race…** – *Der Simulationsmodus ist an: Du musst nicht fahren. Das Ergebnis wird in wenigen Sekunden erzeugt.* – statt des üblichen, und die App tritt nicht beiseite, um dem Spiel den Bildschirm zu überlassen.

Der Modus existiert, um Karrierefortschritt zu testen, ohne pro Rennen eine Stunde zu verbrauchen. Er ist standardmäßig aus, und es ist derselbe Schalter wie die Schaltfläche **Race simulation: ON / OFF** auf dem Play-Bildschirm – schaltest du den einen aus, ist der andere aus. Die App merkt sich die Wahl und schiebt sie bei jedem Verbinden ans Spiel, weshalb eine Karriere, in der du ihn vor Wochen eingeschaltet hast, noch heute simuliert.

Ihn auszuschalten verhindert, dass das nächste Rennen erfunden wird. Es macht die bereits verrechneten nicht rückgängig: Die stehen im Spielstand wie jedes andere Ergebnis, und die Meisterschaft ringsherum hat sich mitbewegt. Willst du einen sauberen Lauf, leg ein neues Profil an.

## Driver profile

Eine Zeile und eine Schaltfläche **Edit profile**, die dieselbe Karte öffnet, die du beim Anlegen des Fahrers ausgefüllt hast: Name, Geschlecht, Nationalität, Geburtsdatum. Das Feld für die Nationalität ist ein Suchfeld und nimmt ein Länderkürzel oder den Namen auf Englisch oder Spanisch.

Das Bearbeiten richtet keinen Schaden an – *Deine Credits, dein Kalender und dein Karrierefortschritt bleiben unangetastet.* Ein Name, der bereits einem Fahrer im Feld gehört, wird abgewiesen, mit **That name belongs to a driver on the grid. Pick another one.** Siehe [Deinen Fahrer anlegen](DE-Creating-Your-Driver).

## Profiles

Deine Karrieren, höchstens drei, mit dem Hinweis *Multiple careers at once: each profile keeps its own save*.

Jede Zeile ist eine Karriere. Die, die du spielst, trägt einen Punkt und **ACTIVE** und hat keine Schaltflächen; die übrigen bieten **Switch** und **Delete**. Löschen braucht zwei Klicks: Der erste färbt die Schaltfläche rot und ändert sie zu **Delete forever?**, und erst der zweite löscht. Wartest du ein paar Sekunden, entschärft sie sich selbst, und das Scharfschalten einer anderen Zeile entschärft die erste. Rückgängig geht nichts.

Die gestrichelte Zeile unten legt eine an: ein Name, dann **Career** oder **Sandbox**, dann **Create**.

- **Career** – *Reguläre Karriere: Du beginnst als Neuling mit dem vollständigen Einstieg.*
- **Sandbox** – *Sandkasten: alles von Anfang an freigeschaltet, plus 10.000.000 CR. Kein Einstufungsrennen.* Eine Sandkasten-Karriere trägt für den Rest ihres Lebens ein Abzeichen **SANDBOX** in ihrer Zeile.

Bei drei Karrieren wird die Schaltfläche **Create** ausgegraut und die Zeile darunter bernsteinfarben: **Max 3 profiles — delete one to add another.**

Ein Wechsel oder eine Neuanlage schreibt die KI-Startfelder neu, deshalb erscheint ein bernsteinfarbenes Banner **Restart AMS2**: *Die Startfelder wurden für dieses Profil neu erzeugt. Starte AMS2 neu, um sie zu übernehmen.* Die Startfelder auf der Strecke sind die, die das Spiel beim Start gelesen hat; bis zum Neustart fährst du also gegen die Rivalen der vorherigen Karriere. **Got it** schließt das Banner. Das Löschen einer Karriere ruft es nicht hervor: Am Feld, gegen das du fährst, hat sich nichts geändert.

## Content & DLC

Eine Zeile mit einer Schaltfläche **Manage**, die eine Liste aller AMS2-Pakete öffnet, jedes markiert als **Track pack**, **Car pack** oder **Cars & tracks**, und jedes mit drei Schaltflächen: **Auto**, **On** und **Off**.

**Auto** folgt dem, was der Mod in deiner Installation findet, und die Zeile unter dem Paketnamen sagt dir das Ergebnis – **Detected** oder **Not detected**, dann **on by detection** oder **off by detection**. **On** und **Off** sind deine eigene Entscheidung und überstehen Spielaktualisierungen und erneute Erkennungen.

Ein Paket auf **Off** lässt den ganzen Mod so tun, als besäßest du es nicht: Seine Autos verschwinden aus den Startfeldern, seine Serien sperren, und Läufe auf seinen Strecken werden auf eine Ersatzstrecke verlegt. Genau dafür ist es da – um zu prüfen, was ein Freund ohne dieses Paket sieht, oder um eine Ersetzung zu erzwingen, die dir lieber ist. Wie diese Ersetzungen im Kalender aussehen, behandelt [DLC und fehlende Inhalte](DE-DLC-And-Missing-Content).

Ein Paket, das dein Steam-Konto nicht hat, trägt ein bernsteinfarbenes **Not in your Steam account**, und seine Schaltfläche **On** lässt sich nicht drücken: Der Mod fährt keine Inhalte, die das Konto nicht gekauft hat. **Off** und **Auto** funktionieren daran weiterhin.

Hat der Mod die Kataloge des Spiels noch nicht gelesen, sagt es eine bernsteinfarbene Zeile: **Waiting for the game catalog — launch AMS2 once to detect your content.** Der Besitzstand braucht nach dem Spielstart ein paar Sekunden, sieht die Liste direkt nach dem Start also falsch aus, schließ sie und drück erneut **Manage** – sie wird bei jedem Öffnen neu gelesen.

## Controller / wheel

Der Untertitel ist die Zusammenfassung: *Navigate the app with the D-pad or stick; A to select, B to go back, LB/RB switch tabs.*

**Detected devices** listet, was die App tatsächlich sieht, eine Zeile je Gerät, mit Tasten- und Achsenzahl und der Live-Anzeige dessen, was du gerade drückst – **Button 3**, **Axis 9 (-0.71)**. Diese Live-Spalte ist die Diagnose: Bewegt sie sich, erreicht das Gerät die App.

Eine leere Liste heißt nicht, dass dein Controller kaputt ist, und die App sagt das auch: *No device detected yet. Press a button on your controller or wheel with this window in front: the browser does not reveal a device until you do.* Der Zähler oben rechts im Block liest sich bis dahin **No controller** und danach **Controller connected**.

**Controller control** **On** / **Off** schaltet die Fokusnavigation frei. Schalt sie ein und wähl ein Gerät in der Liste aus, und darunter erscheinen acht belegbare Aktionen: **Up**, **Down**, **Left**, **Right**, **Select / confirm**, **Back**, **Previous tab**, **Next tab**. Drück eine, und sie liest sich **Press a button…**, bis du an diesem Gerät etwas drückst; ein erneuter Klick auf dieselbe Zeile bricht ab. Das Steuerkreuz eines Lenkrads kommt als Achse an und wird akzeptiert.

Jedes Gerät behält seine eigene Belegung, und alle arbeiten gleichzeitig, ein Lenkrad und ein Gamepad am selben PC streiten sich also nicht darum, wer aktiv ist. Ein Gerät mit eigener Belegung wird in der Liste als **custom** markiert, und **Reset to defaults** setzt nur das gerade ausgewählte zurück.

Die Tastatur ist davon getrennt und immer aktiv, Schalter hin oder her: Die Pfeiltasten bewegen den Fokus, Enter aktiviert, Escape geht zurück, und Q und E wechseln die Reiter. Reiter sind bewusst nicht mit den Pfeiltasten erreichbar. Siehe [Ohne Maus navigieren](DE-Navigating-Without-A-Mouse).

## Performance

Eine einzige Einstellung: **Most cars on track**, mit **No limit**, **32**, **24**, **20** und **16**.

*Größere Startfelder werden auf diese Zahl gestutzt. Kleinere bleiben unangetastet, und ein Mehrklassenwochenende teilt das Limit unter seinen Klassen auf.* Es ist eine Einstellung zu deinem PC und nicht zu einer Karriere, alle drei Karrieren teilen sie sich also.

Sie greift nicht mitten im Flug. Das Kleingedruckte lautet **Applies the next time you launch the game**, und in dem Moment, in dem du sie änderst, wird die Zeile bernsteinfarben und benennt die Falle: **New limit saved. AMS2 reads it when it starts — if the game is open right now, restart it to race with this limit.** Wie das Feld bis zu dieser Zahl aufgefüllt wird, behandelt [Gegner und Startfelder](DE-Rivals-And-Grids).

## Game assets

Die Autofotos und Streckenkarten, die dir die App zeigt, werden beim ersten Start aus deiner eigenen AMS2-Installation erzeugt. **Regenerate** lässt das erneut laufen: *Nach einem AMS2-Update erneut erzeugen, um neue Autos und Strecken aufzunehmen. Vorhandene Bilder bleiben erhalten; nur fehlende werden angelegt.*

Während der Arbeit meldet es **Generating… 12/340** und endet mit einer Zählung neuer Bilder, gescheiterter und bereits vorhandener. Zwei Fehlschläge erklären sich selbst, statt einen Fehlercode auszugeben: Der Extraktionsschritt braucht die 64-Bit-.NET-Laufzeitumgebung und sagt, wo es sie gibt, falls sie fehlt; und er sagt dir, dass du neu installieren sollst, wenn das mitgelieferte Extraktionswerkzeug beschädigt oder von einem Virenscanner in Quarantäne gesteckt wurde.

## Support

**Activity log** und eine Schaltfläche **View log**, die `%LOCALAPPDATA%\ZeroToApex\logs` im Explorer öffnet. In diesem Ordner liegen die Dateien, die du an einen Problembericht hängst: Rennen, Käufe, Änderungen der Schwierigkeit, Aktionen der App und der genaue Pfad jedes Bildes, das nicht geladen werden konnte.

Die Schaltfläche öffnet den Ordner auch dann, wenn noch nichts hineingeschrieben wurde. [Einen Fehler melden](DE-Reporting-A-Bug) sagt, welche Datei welche ist und was du schicken sollst.

## Updates

**Current version:** mit deiner Versionsnummer und eine Schaltfläche, die sich mit dem Zustand ändert.

| Was die Zeile sagt | Was die Schaltfläche ist |
|---|---|
| **Checking…** | **Check for updates**, deaktiviert |
| **You are up to date** | **Check for updates** |
| **Version 0.6.5 available** | **Install now** |
| **Downloading… 47%** | **Check for updates**, deaktiviert |
| **Restarting to apply the update…** | **Check for updates**, deaktiviert |
| **Update error:** mit dem Grund | **Check for updates** |

Steht ein Update bereit, öffnet sich darunter eine Zusammenfassung **What's new** mit einer Überschrift je Änderung und einem Änderungszähler; **Show the detail** klappt den Absatz hinter jeder Überschrift auf, **Headlines only** faltet ihn wieder zusammen. Es ist dieselbe Zusammenfassung, die die App dir beim Start zeigt. **Install now** lädt herunter und startet die App neu, um es zu übernehmen. Siehe [Aktualisieren und deinstallieren](DE-Updating-And-Uninstalling).

## Account

Ob dein Patreon verknüpft ist, und die Schaltfläche, das zu ändern. Die Zeile lautet **Not connected**, **Waiting for Patreon in your browser…**, **Connected · Free** / **Supporter** / **Supporter Plus**, **Session expired — reconnect** oder **Account error:** mit dem Grund in Rot.

**Connect Patreon** öffnet Patreon in deinem Browser, und die Zeile wechselt in den Wartezustand, mit **Cancel** daneben. Nach dem Verbinden wird die Schaltfläche zu **Disconnect**. Die Verknüpfung bleibt über Starts hinweg erhalten, das wird also einmal gefragt und nicht bei jedem Öffnen der App.

Die Stufe entscheidet, ob ein Sonderevent für Unterstützer spielbar oder nur eine gesperrte Vorschau ist; Verbinden und Trennen schaltet es auf der Stelle frei oder wieder zu, ohne Neustart der App. Läuft eine Sitzung ab, fällst du von selbst auf **Free** zurück, und das Event sperrt mit. Siehe [Special Events](DE-Special-Events).

## Was nicht in Settings steht

- **Die Sprache der Oberfläche.** Das ist die Schaltfläche **EN** / **ES** in der oberen Leiste, neben deinen Credits.
- **Das Feld im Headset** – ob es erscheint, wie groß, wie weit weg und welche Taste es anklickt. Das liegt neben der Schaltfläche **Play**, weil es dort wirksam wird.
- **Die Renndistanz.** Die wird pro Rennen gewählt, auf dem Vorstartbildschirm.
- **Hilfen, Schaden und Strafen.** Der Mod schreibt sie in keinem Schwierigkeitsmodus. Sie bleiben, wo du sie in den Optionen von AMS2 eingestellt hast.
- **Low RAM** und **Restore originals**, die Schaltfläche, die dir deine eigenen KI-Fahrerdateien zurückgibt. Beide liegen auf dem Play-Bildschirm.

## Wenn etwas seltsam aussieht

- **„Ich gewinne alles, ohne zu fahren, und die Ergebnisse wirken erfunden“** – **Race simulation (debug)** ist an. Achte auf den bernsteinfarbenen Chip **SIM** in der oberen Leiste, neben deinen Credits; der Schalter liegt in **Settings** → **App preferences**, und eine Kopie davon auf dem Play-Bildschirm. Schalt ihn aus, und das nächste Rennen startet wirklich im Spiel. Die bereits erfundenen Ergebnisse bleiben im Spielstand.
- **„Jedes Rennen ist ein Podium, und ich fasse das Lenkrad nie an“** – derselbe Schalter. Der Wartebildschirm sagt **Simulating race…**, statt dich zum Fahren aufzufordern; das ist der Hinweis, noch bevor das Ergebnis da ist.
- **„Ich finde Settings gar nicht“** – die Reiter erscheinen erst, wenn die App mit AMS2 verbunden ist. Davor gibt es nur den Play-Bildschirm.
- **„Share race data und Content & DLC stehen nicht auf dem Bildschirm“** – der im Spiel geladene Mod ist älter als die App. Schließ AMS2 und starte es erneut über **Play**.
- **„Mein Controller sagt No controller, funktioniert aber im Spiel“** – drück eine Taste daran, während das App-Fenster im Vordergrund ist. Vorher erscheint in **Detected devices** nichts.
- **„Die acht Tastenzeilen sind nicht da“** – **Controller control** muss **On** sein, und in **Detected devices** muss ein Gerät ausgewählt sein: Die Zeilen gehören zum ausgewählten Gerät.
- **„Ich habe die Tasten neu belegt, und mein anderes Lenkrad hat seine Einstellungen verloren“** – hat es nicht. Belegungen gelten pro Gerät, und **Reset to defaults** rührt nur das in der Liste ausgewählte an.
- **„Ich habe Most cars on track gesetzt, und das Feld ist gleich groß“** – es greift beim nächsten Start. War AMS2 beim Ändern offen, schließ das Spiel und öffne es erneut.
- **„Ein DLC, das ich besitze, zeigt Not detected“** – prüf, ob es auf **Auto**, **On** oder **Off** steht. Auf **Auto** sagt die Zeile unter dem Paket, was die Erkennung ergeben hat; setz es auf **On**, um sie zu überstimmen, und diese Wahl übersteht Spielaktualisierungen.
- **„Die On-Schaltfläche eines Pakets tut nichts“** – die Zeile sagt **Not in your Steam account**. Der Mod aktiviert keine Inhalte, die das Konto nicht besitzt; **Off** und **Auto** funktionieren weiterhin.
- **„Career pace hat keine Schaltflächen“** – es lässt sich nicht ändern. Es steht mit dem Anlegen der Karriere fest; ein anderes Tempo braucht ein neues Profil.
- **„Ich habe das Profil gewechselt, und auf der Strecke sind die falschen Rivalen“** – starte AMS2 neu. Das bernsteinfarbene Banner **Restart AMS2** in **Profiles** sagt genau das: Das Spiel hat die Startfelder beim Start gelesen.
- **„Ich habe versehentlich eine Karriere gelöscht“** – dafür sind zwei Klicks nötig, und es gibt kein Rückgängig. Zurück bringt sie nur eine Kopie ihres Ordners, die du selbst angelegt hast.
- **„Das Neuerzeugen der Bilder scheitert sofort“** – lies die Meldung. Eine fehlende 64-Bit-.NET-Laufzeitumgebung und ein beschädigtes Extraktionswerkzeug sagen beide, was los ist und was zu tun ist; alles andere landet im Protokoll.
- **„Oben rechts steht REP, und die Zahl sieht aus wie mein Rating“** – es ist dein Rating. Die Beschriftung sitzt falsch und wird korrigiert; deine Reputationspunkte stehen in **Market** unter **REPUTATION**.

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

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
