# Einen Fehler melden

Eine Meldung, die behoben wird, hat vier Teile: was du erwartet hast, was stattdessen passiert ist, ungefähr wann es passiert ist, und die zwei Protokolldateien, die der Mod genau dafür führt.

## Die vier Teile

Drei davon kannst nur du schreiben. Nichts im Protokoll sagt sie.

1. **Was du erwartet hast.** „Ich hatte erwartet, das Angebot unterschreiben zu können."
2. **Was stattdessen passiert ist.** „Der Knopf tat nichts."
3. **Wann, und wie oft.** Die Uhrzeit lässt deine Zeile in Sekunden finden. Ob es jedes Mal passiert oder einmal passiert ist, entscheidet, wie es verfolgt wird.
4. **Die Protokolle.** Als Dateien angehängt, nicht als Screenshots von Dateien.

Dann der Zusammenhang, der es eingrenzt: welche Karriere, deine Version aus **Settings** → **Updates** → **Current version:** (Einstellungen → Updates → aktuelle Version) und ob AMS2 offen war oder du allein in der App warst. Geht es um ein Rennen, nenn Serie, Lauf, Klasse und Strecke. Geht es um ein Cockpit, nenn das Team.

Das Nützlichste, was du tun kannst, bevor du irgendetwas schickst: den Fehler einmal sauber nachstellen. App neu starten, die kürzeste Abfolge fahren, die ihn auslöst, aufhören, Protokolle kopieren. Eine Datei über einen Versuch ist mehr wert als eine Datei über einen ganzen Abend.

## Die zwei Dateien

**Settings** → **Support** enthält eine Karte, **Activity log**: *A single file with everything that happened: races, purchases, difficulty changes, app actions. If something goes wrong, share this file with your report.* Also eine einzelne Datei mit allem, was passiert ist – teile sie, wenn etwas schiefgeht. Der Knopf **View log** daneben öffnet `%LOCALAPPDATA%\ZeroToApex\logs` im Explorer.

Dort liegen zwei Dateien, und du brauchst beide.

| Datei | Was sie ist |
|---|---|
| `zta_support.log` | Deine Sitzung in Sätzen ausgeschrieben: was du geöffnet hast, was der Mod getan hat, was fehlgeschlagen ist und warum. Diese hier liest du selbst, bevor du irgendetwas schreibst. |
| `zta_engine.log` | Die Einzelheiten aus dem Inneren von AMS2. Viel länger und viel technischer. Häng sie trotzdem an, denn ein Absturz wird hier und nirgendwo sonst erklärt. |

Beide sind reiner Text, und beide stempeln jede Zeile mit Datum und Uhrzeit auf die Millisekunde genau. So wird eine Zeile in der einen einer Zeile in der anderen zugeordnet – und dem Moment, an den du dich erinnerst.

Keine der beiden wächst endlos. Wird eine sehr groß, fängt der Mod sie beim nächsten Start neu an und schreibt eine Zeile darüber, kopier sie also bald nach dem Problem heraus und nicht erst drei Sitzungen später.

## Was schon drinsteht, damit du es nicht tippen musst

- Die Version der App und die Sprache der Oberfläche, in der ersten Zeile der Sitzung.
- Jeder Ordner, den die App beim Start gesucht hat, jeweils als gefunden oder fehlend markiert.
- Jeder Bildschirm, den du geöffnet hast, in der richtigen Reihenfolge, und bei Angeboten, Verhandlungen und Veranstaltungen die Kennung dessen, was du gerade angesehen hast.
- Jede Aktion, die die App ans Spiel geschickt hat, und was zurückkam, Ablehnungen eingeschlossen, mit ausgeschriebener Begründung. Ein Befehl, der das Spiel nie erreicht hat, wird genau als solcher festgehalten.
- Zu jedem Rennen: deine Zielposition, die Größe des Feldes, Serie, Klasse und Strecke sowie deine schnellste Runde.
- Ob jeder Wert des Rennaufbaus im Spiel angekommen ist – und welche nicht.
- Jede Geldbewegung, mit ihrer Ursache.
- Änderungen der Schwierigkeit, eine Zeile je Kategorie, samt dem, was das Kalibrierungsrennen gemessen hat, und jedem Rennen, das der Mod nicht gewertet hat.
- Autofotos, Streckenkarten und Paketbilder, die nicht geladen werden konnten, mit dem genauen Pfad, der fehlgeschlagen ist.
- Spielstände, die nicht geschrieben werden konnten, und ob dein vorheriger Spielstand überlebt hat.
- Abstürze der Oberfläche. Der Bildschirm **Something went wrong** schreibt den Fehler ins Protokoll, *bevor* er erscheint – er ist also schon festgehalten, wenn du **Restart the app** drückst.

Für den letzten Punkt gibt es eine Obergrenze. Nach einer Reihe von Oberflächenfehlern in einer Sitzung hört das Protokoll auf, sie aufzuzeichnen, und schreibt eine Zeile darüber; identische Fehler hintereinander werden zu einem zusammengefasst. Beides gibt es, damit ein kaputter Bildschirm nicht alles andere zuschüttet, und beides ist ein Grund, neu zu starten und den Fehler einmal nachzustellen, statt eine Stunde weiterzuspielen.

## Lies zuerst das Protokoll, denn manche Fehler nennen ihre eigene Lösung

Es ist so geschrieben, dass du es liest, nicht nur wir.

Wenn AMS2 unser Startfeld wegwirft und du gegen generische Fahrer fährst, sagt das Protokoll das, listet die nicht erkannten Fahrer auf und gibt die Lösung: das Lackierungspaket entfernen oder deaktivieren, oder die Startfelder in **Settings** neu erzeugen und AMS2 neu starten. Wenn eine Strecke eine Aero-Kit-Variante einer Klasse fährt, die der Mod noch nicht abdeckt, sagt das Protokoll, dass das Lackierungspaket *nicht* schuld ist, und bittet dich, den Klassennamen zu melden, den es ausdruckt. Wenn ein anderes Programm sich um den Renderer des Spiels legt und das Overlay im Spiel nicht zeichnen kann, nennt es dieses Programm und die abzuschaltende Einstellung. Wenn der Rennaufbau nicht rechtzeitig angewendet werden konnte, sagt es, welche Teile so geblieben sind, wie das Spiel sie hatte. Wenn das Shared Memory während eines Rennens verstummt, sagt es dir, dass das Rennen nicht gewertet werden kann, und verweist auf **Options** → **System** → **Shared Memory** = **"Project CARS 2"** in AMS2.

Wo eine Zeile eine Lösung mitbringt, musst du vielleicht gar nichts melden. Wo sie es nicht tut, ist die Zeile einzufügen besser, als sie zu beschreiben.

## Nachdem AMS2 sich selbst geschlossen hat

Starte die App und verbinde erneut. Das Support-Protokoll eröffnet die neue Sitzung mit einer Zeile, dass die vorige Spielsitzung in einem Absturz endete, und nennt die Komponente, die das Spiel zu Fall gebracht hat. Diese eine Zeile ist meist die ganze Meldung.

Neben den Protokollen kann außerdem eine Datei namens `zta_crash_<date>_<time>.dmp` auftauchen. Sie ist eine Momentaufnahme des Spiels im Augenblick seines Todes, und es werden nur die drei jüngsten aufbewahrt, damit sie deine Festplatte nicht füllen. Sie ist groß, schick sie also nur, wenn du danach gefragt wirst. Zuerst gelesen wird die Zeile im Protokoll.

## Was schon bekannt ist

Das hier erneut zu melden kostet dich Zeit und sagt uns nichts Neues.

**Die REP-Zahl oben rechts in der Ecke.** Unter deinem Namen zeigt die App die Beschriftung **REP** und eine vierstellige Zahl. Diese Zahl ist dein Rating, nicht dein Ruf. Das sind zwei verschiedene Dinge: Das Rating ist dein sportliches Niveau und immer vierstellig, während Ruf-Punkte bei null anfangen und lange klein bleiben. Die Beschriftung sitzt an der falschen Stelle und wird korrigiert. Bis dahin lies diese Ecke als dein Rating, und deine Ruf-Punkte liest du in **Market** (dem Fahrermarkt), unter **REPUTATION**. [Glossar](DE-Glossary) legt dar, welche Zahl welche ist und wo jede davon steht.

**Safe mode: this AMS2 build is not supported; game actions are disabled.** und der Hinweis **AMS2 version not supported** sind der Mod, der sich weigert, gegen eine AMS2-Version zu laufen, gegen die er nicht geprüft wurde. Das ist eine Absicherung und kein Fehler. Was uns hilft, ist die Angabe, auf welcher AMS2-Version du bist.

**Requires DLC** bei einer Serie und ein Lauf, der an eine Strecke gebunden ist, die du nicht besitzt, sind fehlende Inhalte und kein Fehler. Das Protokoll nennt das Paket.

[Bekannte Grenzen](DE-Known-Limitations) trägt den Rest der Liste.

## Wohin damit

**Join the Discord** ist der Knopf unten in der rechten Spalte im **Hub** (auf der Startseite) und im Play-Fenster, solange das Spiel noch nicht verbunden ist. Er öffnet in deinem normalen Browser.

Renndaten zu teilen ist etwas anderes. **Settings** → **Send race data** schickt Klasse, Strecke, Starteinstellungen, Ergebnis und Rundenzeiten jedes Rennens, damit die KI-Schwierigkeit abgestimmt werden kann, und überträgt nie ein Protokoll oder eine Nachricht. Es einzuschalten meldet nichts, und es auszuschalten hindert dich nicht am Melden.

## Wenn etwas nicht stimmt

- **„View log hat einen leeren Ordner geöffnet"** – die App legt den Ordner an, ob etwas hineingeschrieben wurde oder nicht. Ist `zta_support.log` da und `zta_engine.log` nicht, wurde der Mod nie in AMS2 geladen. Genau das ist das Meldenswerte, und die erste Datei erklärt es.
- **„Die App geht überhaupt nicht mehr auf, es gibt also kein Protokoll"** – der Ordner enthält weiterhin die letzte Sitzung, die gelaufen ist. Ihre letzten Zeilen sind der beste vorhandene Beleg. Schick sie, und sag dazu, dass das der Lauf vor dem gescheiterten ist.
- **„Das Protokoll bricht mitten in meiner Sitzung ab"** – es hört nach einer Reihe von Oberflächenfehlern auf, sie aufzuzeichnen, und schreibt eine Zeile darüber. Neu starten, einmal nachstellen, diese kürzere Datei schicken.
- **„Der ganze Abend steht in der Datei und ich weiß nicht, was zählt"** – geh nach der Uhrzeit. Jede Zeile trägt eine, auf die Millisekunde genau.
- **„Die Datei ist zu groß zum Anhängen"** – pack sie in ein Archiv, oder kürze sie auf die Minuten um den Fehler herum und sag dazu, dass du gekürzt hast.
- **„Ich will meine Ordnerpfade nicht veröffentlichen"** – die Startzeilen listen die Pfade auf, die die App geprüft hat, und darin steht dein Windows-Benutzername. Der Name deines Fahrers steht ebenfalls drin. Nimm das vor dem Posten heraus. Sonst wird nichts über deinen PC aufgezeichnet.
- **„Ich finde meine Versionsnummer nicht"** – **Settings** → **Updates**, die Zeile mit **Current version:**.
- **„Ich habe Something went wrong bekommen und neu gestartet, bevor ich etwas kopiert habe"** – der Fehler wurde geschrieben, bevor der Bildschirm erschien, und ein Neustart löscht die Datei nicht. Er steht noch drin.
- **„Mein Rennen wurde nicht gewertet und ich will das melden"** – such zuerst die Zeile zum Shared Memory. Steht sie da, liegt die Lösung in den Optionen von AMS2, und dieses Rennen ist so oder so verloren.

## Siehe auch

- [Fehlersuche](DE-Troubleshooting)
- [Bekannte Grenzen](DE-Known-Limitations)
- [Wo dein Speicherstand liegt](DE-Where-Your-Save-Lives)
- [Settings](DE-Settings)
- [Glossar](DE-Glossary)
- [Versionen und Updates](DE-Versions-And-Updates)
- [Fehlersuche im VR](DE-VR-Troubleshooting)

---

[English](Reporting-A-Bug) · [Español](ES-Reporting-A-Bug) · [Português](PT-Reporting-A-Bug) · [Italiano](IT-Reporting-A-Bug) · **Deutsch** · [Français](FR-Reporting-A-Bug) · [Русский](RU-Reporting-A-Bug) · [한국어](KO-Reporting-A-Bug)

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
