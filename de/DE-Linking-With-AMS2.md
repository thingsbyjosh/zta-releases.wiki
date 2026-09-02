# Die Verbindung mit AMS2

Zero to Apex läuft in Automobilista 2. Solange die beiden nicht verbunden sind, bekommst du den **Play**-Bildschirm und sonst nichts: keine Reiter, keine Karriere. Die App stellt diese Verbindung jedes Mal selbst her, vom Knopf **Play** aus.

## Die App muss das Spiel starten

Drücke **Play**, und der Knopf meldet jeden Schritt, während er passiert: **Launching AMS2…**, **Waiting for AMS2…**, **Linking with AMS2…**, **Connecting…**. Hinter diesen Worten legt die App ihre Overlay-Datei in deinen Automobilista-2-Ordner, startet das Spiel über Steam, wartet darauf, dass es erscheint, und bleibt dann mit ihm im Gespräch, solange du spielst.

Auf die Reihenfolge kommt es an, und die App sagt das auch selbst, wenn sie das Spiel für dich neu starten muss: **AMS2 is already open. Windows only reads the overlay file when the game starts, so it has to be restarted. Any race in progress will be lost.** An ein Spiel, das bereits läuft, kann man sich nachträglich nicht anhängen. Einen zweiten Weg hinein gibt es nicht.

Unter dem Knopf entscheidet **Game launch mode**, wie das Spiel gestartet wird: **Flat** oder **VR**. Wählst du **VR**, klappt darunter die Liste der Laufzeitumgebungen auf – **SteamVR**, **Oculus VR**, **Choose in Steam** – zusammen mit den Einstellungen für das Panel im Headset.

## AMS2 selbst zu starten verbindet nicht, und es gibt keine Einstellung dafür

Diese Datei heißt `dinput8.dll` und liegt neben der ausführbaren Datei des Spiels. Die App kopiert sie dorthin, wenn du **Play** drückst, und holt sie wieder heraus, wenn du die App schließt; wurde die App abgeschossen statt geschlossen, wird die zurückgebliebene Kopie beim nächsten Öffnen entfernt. Ist sie nicht da, bekommst du beim Start von Automobilista 2 aus Steam, über eine Verknüpfung auf dem Desktop oder aus dem Spielordner ein nacktes AMS2: keine Karriere, keine Startfelder von dir, kein aufgezeichnetes Ergebnis. Keine Einstellung ändert das. Geh immer über **Play**.

Zwei Nebenwirkungen dieser Aufräumarbeit sind es wert, gekannt zu werden. Hattest du bereits eine eigene `dinput8.dll` von einem anderen Mod, wird deine zur Seite gelegt, bevor unsere hineinkommt, und zurückgelegt, wenn unsere herausgeht, sodass die beiden sich nie gegenseitig überschreiben. Und Windows lässt die App keine Datei löschen, die das Spiel noch offen hält, weshalb das Schließen der App bei laufendem AMS2 dazu führt, dass die App erst auf das Ende des Spiels wartet. Diese Wartezeit läuft nach etwa einer halben Minute ab. Hält das Spiel länger durch, bleibt die Datei liegen, bis du die App das nächste Mal öffnest – und in dieser Lücke lädt ein selbst gestartetes AMS2 den Mod tatsächlich, nur ohne App, mit der er reden könnte.

Es gibt einen Fall, in dem die App sich absichtlich an ein Spiel hängt, das sie nicht gestartet hat. Schließe die App und lass AMS2 laufen: Der Mod ist im Spiel weiterhin geladen, und wenn du die App wieder öffnest, verbindet sie sich direkt zurück. Nur das meint die Zeile unter dem Knopf mit **Start AMS2 or press Play to link up.** Aus dem kalten Start heraus, mit sauberem Spielordner, verbindet ein selbst gestartetes AMS2 gar nichts.

## Was die einzelnen Zustände auf dem Play-Bildschirm bedeuten

| Was auf dem Bildschirm steht | Was los ist | Was zu tun ist |
|---|---|---|
| **Play** | In dieser Sitzung ist noch nichts verbunden. | Wähle einen Karriereplatz und drücke dann darauf. |
| **Launching AMS2…** → **Waiting for AMS2…** → **Linking with AMS2…** → **Connecting…** | Der normale Ablauf. | Warten. Beim ersten Start bleibt der Knopf ausgegraut, bis er durch ist. |
| **Reconnect** | Du warst verbunden und die Verbindung ist abgerissen. | Drücke darauf. Ist das Spiel weg, wird es erneut gestartet. |
| **AMS2 has closed. Press Reconnect to launch it again.** | Der Spielprozess ist nicht mehr da. | Drücke **Reconnect**. |
| **AMS2 is running but not linked to the app.** | Das Spiel lebt, hat aber noch nicht geantwortet. | Lies den nächsten Absatz, bevor du irgendetwas drückst. |
| **AMS2 didn't start in time.** | Das Spiel ist innerhalb der Wartezeit nicht erschienen. | Siehe unten. Das ist nicht endgültig. |

Der Zustand **not linked** verdient Sorgfalt, denn er taucht auch bei völlig normalen Starts auf. Die App erklärt das Spiel für nicht verbunden, wenn der Spielprozess rund zehn Sekunden lang da ist, ohne zu antworten, und Automobilista 2 braucht bis zu seinem Hauptmenü sehr viel länger als das. Wenn du diese Meldung siehst, während das Spiel noch auf seinen Ladebildschirmen ist, ist nichts kaputt. Lass es in Ruhe: In dem Moment, in dem das Spiel antwortet, wechselt der Bildschirm von selbst zur App. Nimm die Meldung nur ernst, wenn AMS2 schon eine Weile in seinem eigenen Hauptmenü steht.

Diese Meldung endet immer noch mit *Press Link to attach*. Einen Link-Knopf gibt es nicht mehr; auf dem Knopf darunter steht **Restart AMS2**, und ein Druck darauf ist mit Absicht eine zweistufige Sache. Der erste Druck erklärt nur – **AMS2 is already open. Windows only reads the overlay file when the game starts, so it has to be restarted. Any race in progress will be lost.** – und macht daraus **Yes, close and restart**. Geschlossen wird nichts, bis du diesen zweiten drückst.

## „AMS2 didn't start in time"

Die App gibt dem Spiel rund zwei Minuten Zeit zu erscheinen, bevor sie das sagt. Es heißt, dass das Spiel nie aufgetaucht ist, es geht also nicht um die Dateien des Mods: Sicherheitssoftware, die diese festhält, stoppt die App früher, bei **Launching AMS2…**, und das Spiel wird gar nicht erst zum Start aufgefordert. Die üblichen Ursachen liegen alle auf der Steam-Seite:

- Steam aktualisiert das Spiel oder baut Shader. Der erste Start nach einem AMS2-Patch ist der langsame.
- Der Startmodus steht auf **Choose in Steam**, Steam hat also seine eigene Startauswahl geöffnet und wartet auf deine Antwort. Die App kann sie nicht für dich beantworten.
- Der Start wurde in Steam abgebrochen oder weggeklickt, während die App weitergezählt hat.
- Das Spiel liegt auf einer langsamen Platte und startete kalt.

Die Meldung ist nicht das Ende des Versuchs. Die App hört auch danach weiter zu: Wenn AMS2 noch lädt, tu nichts – sobald das Spiel endlich antwortet, geht die App von selbst auf.

Drücke nicht noch einmal **Play**, um nachzuhelfen. Bei bereits laufendem AMS2 schließt **Play** das Spiel und startet es neu, und hier tut es das ohne Rückfrage, weil die Bestätigung nur im Zustand **not linked** existiert. Du würdest die Ladezeit wegwerfen, für die du schon bezahlt hast.

## Wenn die Verbindung blockiert ist statt nur langsam

Zwei Dinge stoppen einen Start, bevor das Spiel überhaupt aufgeht, und sie sehen einander nicht im Geringsten ähnlich.

Das erste hat keine Meldung. Die App muss `dinput8.dll` in deinen Spielordner bekommen, bevor sie irgendetwas startet, und wenn dieser Schritt scheitert, bleibt der Knopf auf **Launching AMS2…** stehen und Steam wird nie gerufen. Auf dem Bildschirm ändert sich sonst nichts, ein Knopf, auf dem seit einer Minute **Launching AMS2…** steht, ohne dass ein Steam-Fenster auftaucht, ist also das Symptom. Die übliche Ursache ist Sicherheitssoftware, die diese Datei in Quarantäne nimmt: Starte die App neu und sieh dann in Windows-Sicherheit unter Viren- & Bedrohungsschutz im Schutzverlauf nach, ob etwas von uns unter Quarantäne steht; wenn ja, installiere aus der offiziellen Veröffentlichung neu und melde die Datei deinem Sicherheitsanbieter als Fehlalarm. Die andere Ursache ist ein AMS2, das sich nach einem bestätigten Neustart nicht schließen lässt, denn die App kann keine Datei überschreiben, die das Spiel festhält – sie wartet rund fünfzehn Sekunden auf das Ende des Spiels und bleibt dann stehen. Schließe das Spiel über Windows und drücke erneut **Play**. So oder so wird das Scheitern ins Support-Protokoll geschrieben.

Das zweite ist ein Feld. **AMS2 version not supported** ist die Kompatibilitätsschranke; es ersetzt die Karriereplätze und den Knopf vollständig und hält den Start auf, bevor das Spiel angefasst wird: *Running on an unvalidated build can crash the game.* Es nennt deine Version und die, gegen die diese Mod-Version geprüft wurde, und bietet **Check for a mod update** an – meist die richtige Antwort, denn auf einen AMS2-Patch folgt normalerweise ein Mod-Update – oder **Continue anyway (at your own risk)**, was trotzdem startet.

Gehst du dieses Risiko ein und stellt sich das Spiel als eine Version heraus, die der Mod nicht kennt, landest du in der App, in der alles lesbar, aber nichts startbar ist. Das Feld **Session** auf dem **Hub** sagt es in voller Länge: **Safe mode: this AMS2 build is not supported; game actions are disabled.** Auf dem Play-Bildschirm erscheint das nie, weil du zu diesem Zeitpunkt schon in der App bist.

## Wenn die Verbindung steht

Oben erscheinen die Reiter, dein Kontostand und dein Name. Das Feld **Session** auf dem **Hub** zeigt den Chip **Connected** und die Zeile **AMS2 is running and attached. Switch to the game window to drive.**

Wenn AMS2 sein Hauptmenü erreicht, holt sich die App in den Vordergrund, in dem Fenstermodus, in dem du sie zuletzt gelassen hast. Das ist **Auto-switch focus**, unter **App preferences** in **Settings**, auf **Automatic** gestellt; schalte es auf **Manual**, und du steuerst die Fenster selbst. In VR mit eingeschaltetem Panel im Headset nimmt sich die App den Fokus absichtlich nicht, denn dem Spiel dort den Fokus zu entziehen kann sein Laden zum Stocken bringen.

Eine Sache in dieser oberen Leiste ist falsch beschriftet. Unter deinem Namen steht **REP**, gefolgt von einer vierstelligen Zahl. Diese Zahl ist dein **Rating**, nicht deine Reputationspunkte – es ist dieselbe Größe, die das Feld **Rating** auf dem **Hub** zeigt, und du kannst die beiden zur Kontrolle nebeneinander halten. Die Beschriftung sitzt an der falschen Stelle und wird korrigiert; bis dahin liest du diese Ecke als dein Rating. Deine Reputationspunkte sind die zwei- oder dreistellige Zahl in **Market**, unter **REPUTATION**.

Zwei Banner können nach dem Verbinden oben quer auftauchen, und beide betreffen die Verbindung und nicht deine Karriere. **Shared Memory disabled in AMS2** bedeutet, dass der Mod deine Ergebnisse überhaupt nicht lesen kann, und trägt die genaue Lösung mit sich. **The grids on track are out of date** bedeutet, dass seit dem Start des Spiels Fahrer die Cockpits gewechselt haben; AMS2 liest die Startfelder nur beim Start, deshalb bietet das Banner **Restart AMS2 now** an, was das Spiel für dich schließt und neu startet, und **Dismiss**, falls du lieber gegen die alten Aufstellungen fährst.

Schließt du die App bei geöffnetem Spiel, fragt sie **Close AMS2 too?**, mit **Close both**, **App only** und **Cancel**.

## Wenn etwas seltsam aussieht

- **„Da steht, AMS2 laufe, sei aber nicht verbunden, und das Spiel ist noch im Ladebildschirm"** – das ist die App, die vom Spiel noch nichts gehört hat. Glaub es erst, wenn AMS2 wirklich im Hauptmenü steht, und drücke bis dahin nicht **Restart AMS2**.
- **„Es sagt, ich soll Link drücken, und es gibt keinen Link-Knopf"** – die Formulierung ist veraltet. Der Knopf unter dieser Zeile heißt **Restart AMS2**, und er fragt nach, bevor er irgendetwas schließt.
- **„Ich habe das Spiel aus Steam gestartet und die App hat sich nie verbunden"** – die App muss das Spiel starten. `dinput8.dll` kommt in deinen Spielordner, wenn du **Play** drückst, und Windows liest sie nur während des Starts, niemals danach. Schließe AMS2 und drücke **Play**.
- **„Es lief in eine Zeitüberschreitung, dabei war der Virenscanner aus und alles"** – **AMS2 didn't start in time.** geht nicht um die Dateien des Mods: Es heißt, dass Steam das Spiel nicht innerhalb von zwei Minuten ans Laufen gebracht hat. Ein beschäftigtes Steam, eine Startauswahl, die auf eine Antwort wartet, oder ein abgebrochener Start. Lass die App offen und drücke nicht erneut **Play**: Sie verbindet sich selbst, sobald das Spiel endlich antwortet.
- **„Es hängt ewig auf Connecting…"** – dort bleibt es nicht lange. Innerhalb weniger Sekunden wird daraus entweder **AMS2 has closed. Press Reconnect to launch it again.** oder **AMS2 is running but not linked to the app.**, und beides hat oben in der Tabelle seine eigene Zeile. Wenn es doch stehen bleibt, antwortet das Spiel langsam statt gar nicht – besonders in VR, wo die Engine rund fünfzehn Sekunden länger für ihre Antwort brauchen kann.
- **„Zwei Kopien des Spiels waren offen und keine hat sich verbunden"** – die Verbindung kann immer nur ein Spiel halten, und die App redet mit der Kopie, die sie zuerst beansprucht hat. Die andere läuft ganz ohne Verbindung. Schließe jede Kopie von AMS2 und drücke dann einmal **Play**.
- **„Play tut nichts und der Knopf bleibt ausgegraut"** – steht dort noch **Play**, ist keine Karriere ausgewählt, und die Zeile darunter sagt **Pick a career, or create one, to start**. Steht dort **Launching AMS2…** und Steam geht nie auf, konnte `dinput8.dll` nicht platziert werden – entweder hat etwas sie in Quarantäne genommen, oder AMS2 wollte sich nicht schließen. Siehe den Abschnitt weiter oben.
- **„Gestern ging es und heute verbindet es nicht"** – hat AMS2 über Nacht ein Update bekommen, bekommst du statt einer Verbindung **AMS2 version not supported**. Nimm **Check for a mod update**.
- **„Die App findet mein Spiel nicht"** – der Spielordner wird einmal gewählt, im Einrichtungsassistenten beim ersten Start, unter **Finding Automobilista 2** → **Game installation**. Die Erkennung liest Steams eigene Bibliotheksliste, das Spiel darf also auf jedem Laufwerk liegen, aber nur, wenn Steam selbst dort installiert wurde, wo Steam es hinlegt. Sonst bekommst du **Not found** und wählst den Ordner mit **Choose folder…**.
- **„Ich muss das jemandem schicken"** – **Settings** → **Support** → **View log** öffnet den Ordner mit den beiden Dateien zum Anhängen. Jeder Startversuch, jeder Pfad, den die App gefunden oder nicht gefunden hat, und jede abgerissene Verbindung stehen dort drin.

## Siehe auch

- [Installation](DE-Installing)
- [Voraussetzungen und Kompatibilität](DE-Requirements-And-Compatibility)
- [Erforderliche AMS2-Einstellungen](DE-Required-AMS2-Settings)
- [Im VR spielen](DE-Playing-In-VR)
- [Fehlersuche im VR](DE-VR-Troubleshooting)
- [Fehlersuche](DE-Troubleshooting)
- [Einen Fehler melden](DE-Reporting-A-Bug)
- [Glossar](DE-Glossary)

---

[English](Linking-With-AMS2) · [Español](ES-Linking-With-AMS2) · [Português](PT-Linking-With-AMS2) · [Italiano](IT-Linking-With-AMS2) · **Deutsch** · [Français](FR-Linking-With-AMS2) · [Русский](RU-Linking-With-AMS2) · [한국어](KO-Linking-With-AMS2)

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
