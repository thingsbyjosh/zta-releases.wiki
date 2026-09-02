# Versionen und Updates

Was die Versionsnummer in der Ecke bedeutet, wie eine neuere auf deinen PC kommt und was sie dabei anfasst.

## Zwei Versionsnummern, die nichts miteinander zu tun haben

**Zero to Apex** hat eine eigene, und sie liest sich wie `0.6.5`. Der **Play**-Bildschirm druckt sie unten links mit einem `v` davor, und **Settings** → **Updates** (Einstellungen → Updates) druckt dasselbe als **Current version:**. Das ist die Nummer, die eine Fehlermeldung braucht.

**Automobilista 2** hat ebenfalls eine, und die gehört dem Spiel. Jede Veröffentlichung des Mods wird gegen bestimmte Builds des Spiels geprüft, und die App nennt sie, wenn es sein muss: Drückst du **Play** auf einem Build, der nicht auf dieser Liste steht, bekommst du das gelbe **AMS2 version not supported**, mit der Version, die es aus deinem Spiel gelesen hat, und denen, die dieser Build unterstützt. Dieses Fenster sagt nicht, dass deine Mod-Installation kaputt ist – meist wurde das Spiel aktualisiert und der Mod ist noch nicht nachgezogen. [Voraussetzungen und Kompatibilität](DE-Requirements-And-Compatibility) behandelt, was dagegen zu tun ist.

## Wie eine neue Version zu dir kommt

Die App fragt von selbst, einmal bei jedem Öffnen, und die Antwort siehst du an zwei Stellen.

Der **Play**-Bildschirm druckt sie unten links in die Zeile, direkt hinter der Version: **You are up to date**, oder **Version 0.6.5 available**, oder den Grund, aus dem die Abfrage fehlgeschlagen ist.

Gibt es etwas Neueres, erscheint zusätzlich ein Fenster mit der Überschrift **Update available** über dem, was du gerade ansiehst, mit Versionsnummer, einer Zusammenfassung der Änderungen sowie **Install now** und **Later**. **Later** legt es bis zum nächsten Öffnen der App weg, es kommt also wieder; es ist kein dauerhaftes Nein. Das Fenster erscheint nie über einem bereits gestarteten Rennen und nie über dem Bildschirm **AMS2 version not supported** – der trägt seinen eigenen Knopf **Check for a mod update**, der zu **Install now** wird, sobald etwas gefunden ist.

Du kannst auch jederzeit selbst fragen, über **Settings** → **Updates** → **Check for updates**. So oder so besteht die Antwort aus einer Zeile.

| Zeile | Was gerade passiert |
|---|---|
| **Checking…** | Es wird gefragt. Der Knopf ist währenddessen deaktiviert. |
| **You are up to date** | Es ist nichts Neueres veröffentlicht. |
| **Version 0.6.5 available** | Doch. Der Knopf wird zu **Install now**. |
| **Downloading… 47%** | **Install now** wurde gedrückt. Die Prozentzahl ist der Download. |
| **Restarting to apply the update…** | Der Download ist fertig und die App schließt sich, um auf der neuen Version zurückzukommen. |
| **Update error:** mit einem Grund | Die Abfrage oder der Download ist fehlgeschlagen. |

**Install now** erledigt die ganze Arbeit: herunterladen, installieren, App für dich neu starten. Updates kommen ausschließlich von der offiziellen Release-Seite, und die App installiert nur eine Veröffentlichung, die die Signatur des Mods trägt.

Eine fehlgeschlagene Abfrage kostet dich nichts und installiert nichts – du bleibst auf der Version, die du hattest. Beim Start ist sie außerdem still: Ohne Verbindung gibt es schlicht kein Fenster, und der Grund taucht in der Zeile auf dem **Play**-Bildschirm und unter **Settings** → **Updates** auf. Drück später erneut **Check for updates**, oder hol dir die Veröffentlichung von Hand.

Schließ Automobilista 2, bevor du installierst. Das Update lässt das Spiel in Ruhe und schließt es nicht für dich, aber die App startet zum Abschließen neu, und ein bereits laufendes Spiel behält den Build, mit dem es gestartet ist. Die App formuliert das so, wenn du dich an ein bereits offenes Spiel anhängen willst: *AMS2 is already open. Windows only reads the overlay file when the game starts, so it has to be restarted. Any race in progress will be lost.*

## Vor dem Installieren lesen, was sich geändert hat

Wartet ein Update, sitzt unter der Versionszeile ein Block **What's new** – im Startfenster und unter **Settings** → **Updates** gleichermaßen, mit demselben Text.

Es ist eine Überschrift je Änderung, mit ihrer Anzahl daneben als **N changes**, gruppiert unter den Überschriften der Versionshinweise: **Fixed**, **Added** und so weiter. Diese Überschriften bleiben auch dann Englisch, wenn die App auf Spanisch steht, denn sie werden direkt aus den Hinweisen übernommen. Die Liste scrollt von selbst, wenn sie lang ist.

**Show the detail** öffnet den Absatz hinter jeder Überschrift, **Headlines only** klappt sie wieder zusammen. Die Installationsanleitung, die die Release-Seite hinten anhängt, ist keine Änderung und wird nicht mitgezählt.

Sind die Hinweise einer Veröffentlichung nicht in dieser Form geschrieben, wird keine Liste gezeichnet, und das Fenster besteht nur aus Versionsnummer und Knöpfen. Es ist nichts kaputt; es gibt nichts zusammenzufassen.

## Was ein Update mit deiner Karriere macht

Nichts. Deine Karrieren liegen in `%LOCALAPPDATA%\ZeroToApex\saves`, und eine Version zu installieren fasst diesen Ordner nicht an. Eine von einem älteren Build geschriebene Karriere wird beim Laden auf den neuen Stand gebracht und behält dabei ihre Schwierigkeit je Kategorie, ihren Wettermodus, ihre Einstellung zu gelben Flaggen und ihre Verträge, und sie bleibt im selben Steckplatz mit demselben Geld, derselben Wertung und demselben Rennprotokoll. Nur eine Deinstallation kann eine Karriere entfernen, und auch nur, wenn du das entsprechende Kästchen setzt. [Wo dein Speicherstand liegt](DE-Where-Your-Save-Lives) hat den Ordner im Detail, und `saves\profiles\` woandershin zu kopieren ist die Sicherung, falls du trotzdem eine willst.

Was ein Update ersetzt, sind die eigenen Daten des Mods: Kalender, Serien, die Leiter, die Liste empfohlener Lackierungen. Das landet beim ersten Start der App nach der Installation – also bei dem Neustart, den das Update ohnehin für dich macht, sodass es schon geschehen ist, wenn du wieder auf die App schaust. Starte vor deinem nächsten Rennen auch Automobilista 2 neu, denn das Spiel liest die Startfelder einmal, beim Start.

## Wenn das Spiel aktualisiert wird statt des Mods

Zwei Dinge lohnen sich.

Neue Autos und Strecken kommen ohne Bilder, bis du **Settings** → **Game assets** → **Regenerate** ausführst, was klar sagt, was es tun wird: *Regenerate after an AMS2 update to pick up new cars and tracks. Existing images are kept; only missing ones are created.* Also: nach einem AMS2-Update neu erzeugen, wobei vorhandene Bilder erhalten bleiben und nur fehlende entstehen.

Und wenn der Mod den neuen Build noch nicht unterstützt, begegnet dir bei **Play** das gelbe **AMS2 version not supported**. **Check for a mod update** ist das Erste, was du versuchen solltest; **Continue anyway (at your own risk)** das Zweite, und es meint, was es sagt.

## Beschriftungen, die diese Version falsch hat

Manches auf dem Bildschirm ist nachweislich falsch und wartet auf eine künftige Version. Es steht hier, damit du keinen Abend damit verbringst zu entscheiden, ob der Fehler bei dir liegt.

Die Beschriftung **REP** oben rechts in der Ecke, unter deinem Namen, zeigt eine vierstellige Zahl. **Diese Zahl ist dein Rating, nicht dein Ruf.** Die Beschriftung sitzt an der falschen Stelle und wird korrigiert. Bis dahin lies diese Ecke als dein Rating: dein sportliches Niveau, das, woran Cockpits und dein Weltranglistenplatz gemessen werden. Deine Ruf-Punkte sind die zwei- oder dreistellige Zahl in **Market** (dem Fahrermarkt), unter der Überschrift **REPUTATION**. Nach einem Rennen zeigt **Results** (Ergebnisse) beide nebeneinander, als **ELO**-Karte und **REP**-Karte, und das ist der schnellste Weg zu sehen, dass es zwei verschiedene Zahlen sind. [Glossar](DE-Glossary) legt dar, was jede davon bewegt.

[Bekannte Grenzen](DE-Known-Limitations) trägt den Rest dessen, was diese Version noch nicht kann.

## Wenn etwas nicht stimmt

- **„Das Update-Fenster kam zurück, obwohl ich Later gedrückt habe"** – **Later** blendet es nur für diese Sitzung aus. Es kommt beim nächsten Öffnen der App wieder und so lange, bis du installierst.
- **„Ich habe Install now gedrückt und die App war weg"** – das ist **Restarting to apply the update…** bei der Arbeit. Gib ihr einen Moment, dann kommt sie auf der neuen Version zurück.
- **„Update error, und nichts wurde installiert"** – es wurde nichts verändert und du bist weiterhin auf der Version, die du hattest. Versuch es erneut; scheitert es dauerhaft, installier die Veröffentlichung von Hand von der offiziellen Seite.
- **„Die App hat nie ein Update erwähnt, dabei gibt es ein neues"** – die Abfrage beim Start schweigt, wenn sie fehlschlägt, und offline sieht genau so aus. Öffne **Settings** → **Updates** und drück **Check for updates**, um den Grund zu sehen.
- **„Settings sagt, ich sei aktuell, aber ich sehe eine neuere Veröffentlichung"** – die App bietet nur das an, was die offizielle Release-Seite als das Neueste führt. Schau später noch einmal, und installier diese Veröffentlichung von Hand, wenn es dabei bleibt.
- **„Das Update-Fenster zeigt keine Liste der Änderungen"** – die Hinweise dieser Veröffentlichung sind nicht in der Form, die die Zusammenfassung liest. Versionsnummer und Knöpfe sind das ganze Fenster, und das Installieren funktioniert normal.
- **„Ich habe aktualisiert und ein Kalender, eine Serie oder die Leiter sieht immer noch aus wie vorher"** – die neuen Daten landen beim ersten Start der App nach der Installation. Schließ die App vollständig, öffne sie erneut und starte dann AMS2 neu, damit das Spiel die Startfelder neu einliest.
- **„Ich habe aktualisiert und meine Karriere ist weg"** – kein Update fasst `saves` an. Prüfe, welcher Steckplatz auf dem **Play**-Bildschirm **Active** zeigt; vielleicht ist ein anderer ausgewählt.
- **„Das gelbe Fenster sagt, meine AMS2-Version werde nicht unterstützt"** – das Spiel ist dem Mod vorausgeeilt. Zuerst **Check for a mod update**, und erst dann **Continue anyway (at your own risk)**.
- **„Neue Autos aus dem letzten AMS2-Update haben kein Foto"** – **Settings** → **Game assets** → **Regenerate**. Es behält die vorhandenen Bilder und erzeugt nur die fehlenden.
- **„In der Ecke steht REP, aber die Zahl sieht aus wie mein ELO"** – es ist dein Rating. Die Beschriftung ist falsch und wird korrigiert. Ruf-Punkte stehen in **Market**, unter **REPUTATION**.
- **„Auf welcher Version bin ich?"** – unten links auf dem **Play**-Bildschirm oder unter **Settings** → **Updates**. Beide drucken dieselbe Nummer, und das ist die, die du nennen solltest.

## Siehe auch

- [Aktualisieren und deinstallieren](DE-Updating-And-Uninstalling)
- [Voraussetzungen und Kompatibilität](DE-Requirements-And-Compatibility)
- [Wo dein Speicherstand liegt](DE-Where-Your-Save-Lives)
- [Settings](DE-Settings)
- [Bekannte Grenzen](DE-Known-Limitations)
- [Einen Fehler melden](DE-Reporting-A-Bug)
- [Glossar](DE-Glossary)

---

[English](Versions-And-Updates) · [Español](ES-Versions-And-Updates) · [Português](PT-Versions-And-Updates) · [Italiano](IT-Versions-And-Updates) · **Deutsch** · [Français](FR-Versions-And-Updates) · [Русский](RU-Versions-And-Updates) · [한국어](KO-Versions-And-Updates)

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
