# Wo dein Speicherstand liegt

Alles, was Zero to Apex über dich schreibt, sitzt in einem einzigen Ordner auf deinem PC, und jede deiner Karrieren ist darin ein eigener Ordner.

## Der Ordner

`%LOCALAPPDATA%\ZeroToApex`. Füge das in die Adresszeile eines beliebigen Explorer-Fensters ein, und er geht auf; ausgeschrieben ist es `C:\Users\<dein Name>\AppData\Local\ZeroToApex`. Die Abkürzung aus der App heraus ist **Einstellungen** → **Support** → **Log ansehen**, was den Unterordner `logs` genau dieses Orts öffnet. Geh eine Ebene höher und du siehst das Ganze.

| Darin | Was es enthält |
|---|---|
| `saves\profiles\` | Ein Ordner pro Karriere. Das ist der Teil, den zu sichern sich lohnt. |
| `saves\active_profile.txt` | Welche dieser Karrieren beim nächsten Spielen geladen wird. |
| `config.json` | Die Einstellungen, die zur App gehören und nicht zu einer Karriere: Sprache, Installationsort von AMS2, das Panel im Headset, **Max. Autos auf der Strecke**. |
| `account.json` | Deine Patreon-Verknüpfung, damit **Einstellungen** → **Konto** nicht bei jedem Start erneut fragt. |
| `logs\` | `zta_support.log` und `zta_engine.log` – die beiden Dateien, die du an einen Fehlerbericht hängst. Sie werden ab einer gewissen Größe rotiert, damit der Ordner nicht endlos wächst. Stirbt die App beim Start, hinterlässt sie hier zusätzlich eine dritte Datei, `app_panic.log`. |
| `data\` | Fahrzeugfotos, Streckenkarten, Kalender, Serien und der Skin-Katalog. Außerdem die aus dem Internet geladenen Sonderveranstaltungen, hier abgelegt, damit sie auch ohne Verbindung funktionieren. Kalender, Serien und empfohlene Lackierungen frischt die App hier von selbst auf, wenn du sie nach einem Update zum ersten Mal öffnest. |
| `cache\` | Was der Mod über die Inhalte deiner AMS2-Installation herausgefunden hat, plus deine Entscheidungen je Paket aus **Einstellungen** → **Inhalte & DLC**. |
| `telemetry_queue.json` | Rennen, die sich beim Beenden nicht senden ließen und darauf warten, dass deine Verbindung zurückkommt. Stellst du **Renndaten teilen** → **Renndaten senden** auf **Aus**, wird das Wartende gelöscht statt gesendet. |

Unersetzlich ist nur `saves\`. Alles andere baut die App wieder auf: Lösche `config.json` und der Willkommensassistent läuft erneut, lösche `data\` und **Einstellungen** → **Spiel-Assets** → **Neu generieren** legt die Bilder wieder an. `cache\` zu löschen kostet dich nur deine Paketentscheidungen, die dann auf **Auto** zurückfallen.

## Drei Karrieren, drei Ordner

Das Fenster Spielen zeigt, bevor es sich mit AMS2 verbindet, **Fahrerprofil** mit drei Slots. Ein belegter Slot ist eine Karriere, die, die du spielst, ist als **Aktiv** markiert, und **Spielen** bleibt deaktiviert, bis eine gewählt ist — *Wähl eine Karriere oder erstell eine, um zu starten*. Ein leerer Slot ist ein Knopf **Neue Karriere** mit großem **+**; ein Druck macht daraus die Wahl des **Karrieretempos**, **Leicht**, **Normal** oder **Schwer**, und eine Wahl erstellt die Karriere und nennt sie **Save 1**, **Save 2** oder **Save 3**. Das Tempo kannst du später in den **Einstellungen** ändern. **Leicht** und **Schwer** bleiben danach als kleiner Chip auf dem Slot sichtbar; **Normal** ist der Standard und zeigt nichts.

Das ✕ in der Ecke eines Platzes fragt **Dieses Profil löschen?**. Bestätige mit **Löschen**, und der Ordner der Karriere geht mit: Geld, Verträge, Meisterschaften, Rennprotokoll, alles. Es gibt kein Rückgängig und keinen Papierkorb.

**Einstellungen** → **Profil** macht dieselben drei Dinge, während das Spiel verbunden ist – **Wechseln**, **Löschen**, was **Für immer löschen?** fragt, und **Erstellen**, was dich einen Namen tippen lässt, statt durchzunummerieren – und kann eines, was das Play-Fenster nicht kann: Eine Karriere lässt sich im Modus **Sandbox** anlegen, *everything unlocked from the start plus 10,000,000 CR. No calibration race.* So oder so ist die Obergrenze dieselbe: **Max 3 profiles — delete one to add another.**

Ein Karrierewechsel schreibt die KI-Startfelder neu, deshalb sagt dir **Einstellungen**, du sollst AMS2 danach neu starten. Auf der Strecke stehen die Felder, die das Spiel beim Start gelesen hat.

## Was zu einer Karriere gehört und was nicht

Ein Karriereordner enthält dein Geld und deine Autos mit den Lackierungen, in denen du sie gekauft hast, deinen Vertrag mit seinen Zielen und Restjahren, deinen Posteingang, Angebote, Bewerbungen und Rivalitäten, deine Rennlizenzen, die Wertungen jeder abgeschlossenen Saison und das Rennprotokoll hinter **Zeiten**. Er enthält auch dein Rating und deine Reputationspunkte, die zwei verschiedene Zahlen sind.

Das Rating ist die vierstellige Zahl neben **RATING** oben rechts; Reputationspunkte werden in den **Ergebnissen** als **REP** angezeigt. [Glossar](DE-Glossary) erklärt, was was ist.

Ein paar Einstellungen wohnen ebenfalls in der Karriere, damit sie sich zwischen deinen dreien unterscheiden können: die adaptive Schwierigkeit jeder Kategorie, deine Wahl bei **Wetterquelle** und die Regel **Safety-Car / Full Course Yellow**. Der Rest – Sprache, die Pfade zu AMS2, das Panel im Headset, **Max. Autos auf der Strecke**, deine Antwort auf **Renndaten senden**, deine Patreon-Verknüpfung – gilt für die ganze App und wird von allen drei Karrieren geteilt.

Die geführten Hinweistexte sind ein dritter Fall. Sie werden von der App selbst gemerkt und nicht in diesem Ordner, und zwar je Installation und nicht je Karriere: Eine neue Karriere spielt sie nicht erneut ab, und den Ordner auf einen anderen PC zu kopieren nimmt sie nicht mit. **Einstellungen** → **Oberflächen-Tutorial** → **Erneut anzeigen** holt sie alle zurück. Dasselbe gilt für eine Handvoll App-Einstellungen, die du außerhalb des Assistenten vornimmst, etwa **Automatischer Fokuswechsel**.

## Wann geschrieben wird

Es gibt keinen Speichern-Knopf. Der Mod schreibt, sobald sich etwas ändert – ein abgerechnetes Rennen, ein unterschriebener Vertrag, eine gekaufte Karte, eine nachjustierte Schwierigkeit – und er schreibt aus AMS2 heraus, deine Karriere wird also nur aufgezeichnet, solange das Spiel verbunden ist. Vor dem Verbinden legt die App lediglich den Ordner der Karriere an und notiert, welchen Platz du gewählt hast.

Jeder Schreibvorgang geht in eine temporäre Datei und ersetzt die alte dann in einem einzigen Schritt, sodass ein unterbrochener Schreibvorgang den vorherigen Speicherstand heil lässt statt einer halben neuen Datei. Eine `career.sav.tmp`, die in einem Karriereordner liegen bleibt, ist das sichtbare Zeichen dafür, dass das Ersetzen nicht durchging; das **Aktivitätsprotokoll** sagt es mit genau diesen Worten.

## Einen sichern oder auf einen anderen PC mitnehmen

Schließe AMS2 und kopiere dann den Ordner der Karriere aus `saves\profiles\` heraus. Dieser Ordner ist die ganze Karriere. Um sie wiederherzustellen oder auf einen anderen Rechner mitzunehmen, legst du ihn zurück nach `saves\profiles\`, und sie taucht beim nächsten Start als Platz im Play-Fenster auf. Das Fenster zeichnet immer nur drei Plätze, ein vierter Ordner wird also schlicht nicht angezeigt: Schaffe vorher Platz.

**Sichere `saves\`, bevor du auf 0.8.3 aktualisierst.** Eine mit 0.8.3 geöffnete Karriere sollte nicht wieder mit 0.8.2 geöffnet werden. Die App behält vor manchen großen Migrationen (0.7.0 und 0.8.0) auch eine eigene Kopie deiner Karrieren; **Einstellungen** → **Support** sagt dir, wo.

Kopiere nur die Karriereordner, wenn das Ziel ein anderer PC ist. Der gesamte `ZeroToApex`-Ordner trägt `config.json` mit sich, und diese Datei enthält den Pfad zu AMS2 auf dem Rechner, von dem du kopiert hast; ein Pfadfeld, um das nachträglich zu korrigieren, gibt es in **Einstellungen** nicht. Hast du alles kopiert und die App verbindet sich nie mit dem Spiel, lösche `config.json` und lass den Willkommensassistenten erneut laufen – deine Karrieren bleiben davon unberührt.

## Eine Karriere aus einer älteren Version hereinholen

Der letzte Schritt des Willkommensassistenten, **Deine Karriere**, bietet **Spielstand importieren** an – *Bring eine career.sav aus einem früheren Build mit.* Er fragt nach dem Ordner, der `career.sav` enthält, nicht nach der Datei selbst; wählst du einen Ordner ohne sie, zeigt er einen Fehler und bleibt auf dem Schritt stehen.

Ein importierter Speicherstand wird in den Ordner `saves\` kopiert und taucht im Play-Fenster als Karriere namens **Default** auf. Wenn du diesen Platz zum ersten Mal auswählst, wird er wie jeder andere in einen eigenen Karriereordner in `saves\profiles\` einsortiert. Speicherstände aus älteren Versionen werden beim Laden auf den aktuellen Stand gebracht und behalten dabei ihre Schwierigkeit je Kategorie, ihren Wettermodus, ihre Gelbflaggen und ihre Verträge.

## Was der Mod außerhalb seines eigenen Ordners schreibt

Deine AMS2-Installation und deinen AMS2-Benutzerordner.

Es schreibt seine KI-Aufstellungen dort nach `UserData\CustomAIDrivers` und sichert jede deiner Dateien, die es beiseiteschieben muss. **Originale wiederherstellen** auf dem Bildschirm **Spielen** gibt sie zurück und entfernt die eigenen des Mods; schließ zuerst AMS2 und rechne damit, dass der Mod seine Aufstellungen beim nächsten Spielen wieder schreibt. Lackierungspakete, die du aufs Fenster ziehst, gehen in die Custom-Livery-Overrides des Spiels und nie in den KI-Ordner, auch wenn das Paket eine eigene mitbringt.

Der Mod lädt außerdem über eine `dinput8.dll`, die im Spielordner abgelegt wird. Sie wird wieder herausgenommen, wenn du die App schließt, Alt+F4 eingeschlossen, und das Deinstallationsprogramm entfernt sie ebenfalls – weshalb das Deinstallationsprogramm darauf besteht, AMS2 vorher zu schließen, denn das Spiel hält diese Datei offen, solange es läuft.

Die einzige Datei, die er außerhalb der Installation anfasst, ist die Anzeigekonfiguration des Spiels, und auch nur, wenn du darum bittest: **Für mich beheben** im Willkommensassistenten stellt AMS2 für dich auf randlos und legt eine Kopie des Originals daneben.

## Aktualisieren, deinstallieren und der alte Ordnername

Eine neue Version zu installieren fasst `saves\` nicht an. Deine Karrieren überleben Updates und Neuinstallationen.

Das Deinstallationsprogramm löscht deine Karrieren nur, wenn du seine Option zum Löschen der Anwendungsdaten anhakst. Lass sie leer, und der Ordner bleibt für die nächste Installation liegen. Hak sie an, und sowohl dieser Ordner als auch der ältere `AMS2Career` werden endgültig entfernt.

Wenn du schon vor der Umbenennung dabei warst, ist `AMS2Career` am selben Ort das ältere Zuhause. Beim ersten Start nach einem Update benennt die App diesen ganzen Ordner in `ZeroToApex` um, und sie tut das nur, solange es noch keinen `ZeroToApex`-Ordner gibt – sie führt keine zwei zusammen und schreibt über keinen drüber. Kann die Umbenennung nicht stattfinden, liest der Mod weiter `AMS2Career` an seinem Platz, deine Karriere lädt also so oder so. Zwei Ordner nebeneinander heißen, dass die Umbenennung nie gelaufen ist: Der Mod benutzt `ZeroToApex`, und was du aus `AMS2Career` noch haben willst, musst du selbst herüberholen.

## Wenn etwas seltsam aussieht

- **„Ich habe die App geöffnet und meine Karriere ist weg"** – sieh nach, bei welchem Platz im Play-Fenster **Aktiv** steht; womöglich ist ein anderer ausgewählt. Zeigt gar kein Platz deine Karriere, suche ihren Ordner in `saves\profiles\`. Ein fehlender Speicherstand ist für den Mod kein Fehler: Er fängt dann einfach eine neue Karriere an.
- **„Der Willkommensassistent kam nach einem Update zurück"** – die App konnte `config.json` nicht lesen und fragt deshalb noch einmal. Deine Karrieren liegen unberührt in `saves\`. Schließe den Assistenten ab und wähle deinen Platz.
- **„In meinem Karriereordner liegt eine career.sav.tmp"** – der letzte Speichervorgang konnte die vorherige Datei nicht ersetzen. Die vorherige ist heil, und der übliche Übeltäter ist ein Virenscanner oder eine Cloud-Synchronisation, die den Ordner offen hält. Nimm `%LOCALAPPDATA%\ZeroToApex` bei beiden aus.
- **„Ich habe den falschen Platz gelöscht"** – er ist weg. Nur eine Kopie, die du selbst gemacht hast, bringt ihn zurück.
- **„Es gibt zwei Ordner und einer hat einen verstümmelten Namen"** – Windows-Benutzernamen mit Akzenten haben früher einen zweiten Ordner mit kaputtem Akzent erzeugt. Der Mod führt ihn beim Start wieder in den richtigen zurück, und die Zusammenführung überschreibt nie eine Datei, die auf der richtigen Seite bereits existiert.
- **„Eine Einstellung, die ich geändert habe, taucht in meiner anderen Karriere auf"** – Sprache, Pfade, das Panel im Headset, **Max. Autos auf der Strecke** und deine Antwort auf **Renndaten senden** werden von allen dreien geteilt. Nur Schwierigkeit, Wetter und die Gelbflaggen-Einstellung gehören zu einer Karriere.
- **„Neben ZeroToApex liegt immer noch ein AMS2Career-Ordner"** – die Umbenennung vom alten Namen ist nie gelaufen, weil der neue Ordner schon existierte. Es wurde nichts zusammengeführt und nichts ging verloren. Der Mod liest `ZeroToApex`; hol dir bei geschlossener App von Hand herüber, was du noch brauchst.
- **„Die App ist offen, aber es wird nichts gespeichert"** – die Karriere wird nur geschrieben, solange AMS2 verbunden ist. Prüfe den Verbindungszustand auf dem Play-Bildschirm: **Nicht mit dem Spiel verbunden** heißt, dass nichts aufgezeichnet wird.

## Siehe auch

- [Installation](DE-Installing)
- [Aktualisieren und deinstallieren](DE-Updating-And-Uninstalling)
- [Settings](DE-Settings)
- [Deinen Fahrer anlegen](DE-Creating-Your-Driver)
- [Glossar](DE-Glossary)
- [Einen Fehler melden](DE-Reporting-A-Bug)
- [Fehlersuche](DE-Troubleshooting)

---

[English](Where-Your-Save-Lives) · [Español](ES-Where-Your-Save-Lives) · [Português](PT-Where-Your-Save-Lives) · [Italiano](IT-Where-Your-Save-Lives) · **Deutsch** · [Français](FR-Where-Your-Save-Lives) · [Русский](RU-Where-Your-Save-Lives) · [한국어](KO-Where-Your-Save-Lives)

_Zero to Apex 0.8.3 - page reviewed 2026-12-22._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
