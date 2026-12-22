# Versionen und Updates

Was die Versionsnummer in der Ecke bedeutet, wie eine neuere auf deinen PC kommt und was sie dabei anfasst.

## Zwei Versionsnummern, die nichts miteinander zu tun haben

**Zero to Apex** hat eine eigene, sie liest sich wie `0.8.3`. Der Bildschirm **Spielen** druckt sie unten links mit einem `v` davor, und **Einstellungen** → **Updates** zeigt dasselbe als **Current version:**. Das ist die Zahl, die ein Fehlerbericht braucht.

**Automobilista 2** hat ebenfalls eine, und die gehört dem Spiel. Jede Veröffentlichung des Mods wird gegen bestimmte Builds des Spiels geprüft, und die App nennt sie, wenn es sein muss: Drückst du **Spielen** auf einem Build, der nicht auf dieser Liste steht, bekommst du das gelbe **AMS2-Version nicht unterstützt**, mit der Version, die es aus deinem Spiel gelesen hat, und denen, die dieser Build unterstützt. Dieses Fenster sagt nicht, dass deine Mod-Installation kaputt ist – meist wurde das Spiel aktualisiert und der Mod ist noch nicht nachgezogen. [Voraussetzungen und Kompatibilität](DE-Requirements-And-Compatibility) behandelt, was dagegen zu tun ist.

## Auf 0.8.3 wechseln

**Diese Version funktioniert nur mit AMS2 V1.7.0.** Auf älteren Spielversionen hält die App mit **AMS2-Version nicht unterstützt** an. Bleibst du auf dem Steam-Zweig `previousbuild`, behalt Zero to Apex 0.8.2.

1. **Sichere deine Spielstände vor der Installation**: `%LocalAppData%\ZeroToApex\saves`.
2. Aktualisiere Automobilista 2 auf 1.7.0 und installiere Zero to Apex 0.8.3. Deine 0.8.2-Karrieren aktualisieren sich beim Öffnen selbst. **Öffne sie nicht wieder mit 0.8.2**: Es kennt die neuen Klassen von AMS2 1.7.0 nicht.
3. Geh zu **Einstellungen** → **Spiel-Assets** → **Neu generieren**. Ohne das erscheinen die Fotos der neuen Autos und Strecken nicht. Ein Hinweis in der Zentrale und in den **Einstellungen** erinnert dich.
4. Bist du Patreon-Unterstützer, melde dich in der App ab und wieder an, um deine Stufe aufzufrischen.

## Wie eine neue Version zu dir kommt

Die App fragt von selbst, einmal bei jedem Öffnen, und die Antwort siehst du an zwei Stellen.

Der Bildschirm **Spielen** zeigt es in der unteren linken Zeile direkt nach der Version: **Du bist aktuell**, **Version 0.8.3 verfügbar** oder den Grund, warum die Prüfung fehlschlug.

Gibt es etwas Neueres, erscheint zusätzlich ein Fenster mit der Überschrift **Update verfügbar** über dem, was du gerade ansiehst, mit Versionsnummer, einer Zusammenfassung der Änderungen sowie **Jetzt installieren** und **Später**. **Später** legt es bis zum nächsten Öffnen der App weg, es kommt also wieder; es ist kein dauerhaftes Nein. Das Fenster erscheint nie über einem bereits gestarteten Rennen und nie über dem Bildschirm **AMS2-Version nicht unterstützt** – der trägt seinen eigenen Knopf **Nach einem Mod-Update suchen**, der zu **Jetzt installieren** wird, sobald etwas gefunden ist.

Du kannst auch jederzeit selbst fragen, über **Einstellungen** → **Updates** → **Nach Updates suchen**. So oder so besteht die Antwort aus einer Zeile.

| Zeile | Was gerade passiert |
|---|---|
| **Wird geprüft…** | Es wird gefragt. Der Knopf ist währenddessen deaktiviert. |
| **Du bist aktuell** | Es ist nichts Neueres veröffentlicht. |
| **Version 0.8.3 verfügbar** | Gibt es eine. Der Knopf wird zu **Jetzt installieren**. |
| **Downloading… 47%** | **Jetzt installieren** wurde gedrückt. Die Prozentzahl ist der Download. |
| **Neustart, um das Update anzuwenden…** | Der Download ist fertig und die App schließt sich, um auf der neuen Version zurückzukommen. |
| **Update error:** mit einem Grund | Die Abfrage oder der Download ist fehlgeschlagen. |

**Jetzt installieren** erledigt die ganze Arbeit: herunterladen, installieren, App für dich neu starten. Updates kommen ausschließlich von der offiziellen Release-Seite, und die App installiert nur eine Veröffentlichung, die die Signatur des Mods trägt.

Eine fehlgeschlagene Abfrage kostet dich nichts und installiert nichts – du bleibst auf der Version, die du hattest. Beim Start ist sie außerdem still: Ohne Verbindung gibt es schlicht kein Fenster, und der Grund taucht in der Zeile auf dem **Spielen**-Bildschirm und unter **Einstellungen** → **Updates** auf. Drück später erneut **Nach Updates suchen**, oder hol dir die Veröffentlichung von Hand.

Schließ Automobilista 2, bevor du installierst. Das Update lässt das Spiel in Ruhe und schließt es nicht für dich, aber die App startet zum Abschließen neu, und ein bereits laufendes Spiel behält den Build, mit dem es gestartet ist. Die App formuliert das so, wenn du dich an ein bereits offenes Spiel anhängen willst: *AMS2 ist bereits geöffnet. Windows liest die Overlay-Datei nur beim Start des Spiels, deshalb muss es neu gestartet werden. Ein laufendes Rennen geht dabei verloren.*

## Vor dem Installieren lesen, was sich geändert hat

Wartet ein Update, sitzt unter der Versionszeile ein Block **Was ist neu** – im Startfenster und unter **Einstellungen** → **Updates** gleichermaßen, mit demselben Text.

Es ist eine Überschrift je Änderung, mit ihrer Anzahl daneben als **N changes**, gruppiert unter den Überschriften der Versionshinweise: **Fixed**, **Added** und so weiter. Diese Überschriften bleiben auch dann Englisch, wenn die App auf Spanisch steht, denn sie werden direkt aus den Hinweisen übernommen. Die Liste scrollt von selbst, wenn sie lang ist.

**Details anzeigen** öffnet den Absatz hinter jeder Überschrift, **Nur Überschriften** klappt sie wieder zusammen. Die Installationsanleitung, die die Release-Seite hinten anhängt, ist keine Änderung und wird nicht mitgezählt.

Sind die Hinweise einer Veröffentlichung nicht in dieser Form geschrieben, wird keine Liste gezeichnet, und das Fenster besteht nur aus Versionsnummer und Knöpfen. Es ist nichts kaputt; es gibt nichts zusammenzufassen.

## Was ein Update mit deiner Karriere macht

Deine Karrieren liegen in `%LOCALAPPDATA%\ZeroToApex\saves`, und das Installieren einer Version rührt diesen Ordner nicht an. Eine von einem älteren Build geschriebene Karriere wird beim Laden im selben Slot auf den neuesten Stand gebracht. Manche Updates ändern den Spielstand dauerhaft: Eine mit 0.8.3 geöffnete Karriere sollte nicht wieder mit 0.8.2 geöffnet werden, kopiere `saves` also vor dem Update woanders hin. In 0.8.3 folgen die Serien F1 1989, 1990 und 1991 den neuen Klassen des Spiels, und deine Autos, dein gewähltes Auto, deine Statistiken und deine Schwierigkeit bleiben bei derselben Serie und Lackierung. [Wo dein Speicherstand liegt](DE-Where-Your-Save-Lives) beschreibt den Ordner im Detail.

Was ein Update außerdem ersetzt, sind die Daten des Mods: Kalender, Serien, die Leiter, die Liste der empfohlenen Lackierungen. Das greift beim ersten Start der App nach der Installation.

## Wenn das Spiel aktualisiert wird statt des Mods

Zwei Dinge lohnen sich.

Neue Autos und Strecken kommen ohne Bilder, bis du **Einstellungen** → **Spiel-Assets** → **Neu generieren** ausführst, was klar sagt, was es tun wird: *Nach einem AMS2-Update neu generieren, um neue Fahrzeuge und Strecken zu erfassen. Vorhandene Bilder bleiben erhalten; es werden nur fehlende erstellt.*

Und wenn der Mod den neuen Build noch nicht unterstützt, begegnet dir bei **Spielen** das gelbe **AMS2-Version nicht unterstützt**. **Nach einem Mod-Update suchen** ist das Erste, was du versuchen solltest; **Trotzdem fortfahren (auf eigenes Risiko)** das Zweite, und es meint, was es sagt.

## Wenn etwas nicht stimmt

- **„Das Update-Fenster kam zurück, obwohl ich Später gedrückt habe"** – **Später** blendet es nur für diese Sitzung aus. Es kommt beim nächsten Öffnen der App wieder und so lange, bis du installierst.
- **„Ich habe Jetzt installieren gedrückt und die App war weg"** – das ist **Neustart, um das Update anzuwenden…** bei der Arbeit. Gib ihr einen Moment, dann kommt sie auf der neuen Version zurück.
- **„Update error, und nichts wurde installiert"** – es wurde nichts verändert und du bist weiterhin auf der Version, die du hattest. Versuch es erneut; scheitert es dauerhaft, installier die Veröffentlichung von Hand von der offiziellen Seite.
- **„Die App hat nie ein Update erwähnt, dabei gibt es ein neues"** – die Abfrage beim Start schweigt, wenn sie fehlschlägt, und offline sieht genau so aus. Öffne **Einstellungen** → **Updates** und drück **Nach Updates suchen**, um den Grund zu sehen.
- **„Die Einstellungen sagen, ich sei aktuell, aber ich sehe eine neuere Veröffentlichung"** – die App bietet nur das an, was die offizielle Release-Seite als das Neueste führt. Schau später noch einmal, und installier diese Veröffentlichung von Hand, wenn es dabei bleibt.
- **„Das Update-Fenster zeigt keine Liste der Änderungen"** – die Hinweise dieser Veröffentlichung sind nicht in der Form, die die Zusammenfassung liest. Versionsnummer und Knöpfe sind das ganze Fenster, und das Installieren funktioniert normal.
- **„Ich habe aktualisiert und ein Kalender, eine Serie oder die Leiter sieht immer noch aus wie vorher"** – die neuen Daten landen beim ersten Start der App nach der Installation. Schließ die App vollständig, öffne sie erneut und starte dann AMS2 neu, damit das Spiel die Startfelder neu einliest.
- **„Ich habe aktualisiert und meine Karriere ist weg"** – kein Update fasst `saves` an. Prüfe, welcher Steckplatz auf dem **Spielen**-Bildschirm **Aktiv** zeigt; vielleicht ist ein anderer ausgewählt.
- **„Das gelbe Fenster sagt, meine AMS2-Version werde nicht unterstützt"** – das Spiel ist dem Mod vorausgeeilt. Zuerst **Nach einem Mod-Update suchen**, und erst dann **Trotzdem fortfahren (auf eigenes Risiko)**.
- **„Neue Autos aus dem letzten AMS2-Update haben kein Foto"** – **Einstellungen** → **Spiel-Assets** → **Neu generieren**. Es behält die vorhandenen Bilder und erzeugt nur die fehlenden.
- **„Auf welcher Version bin ich?"** – unten links auf dem **Spielen**-Bildschirm oder unter **Einstellungen** → **Updates**. Beide drucken dieselbe Nummer, und das ist die, die du nennen solltest.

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

_Zero to Apex 0.8.3 - page reviewed 2026-12-22._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
