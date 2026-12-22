# Skins

Der Reiter, der Lackierungspakete für Automobilista 2 auflistet, dir sagt, welche davon dein Spiel bereits hat, und eines aus einer Datei installiert, die du auf das Fenster ziehst.

## Was dieser Bildschirm ist

**Skins** sitzt in der Reiterleiste nach der **Garage**. Die Unterzeile über dem Titel sagt immer noch **EINSTELLUNGEN · INHALT**, ein Überbleibsel aus der Zeit, als das in den **Einstellungen** lag; inzwischen ist es ein eigener Reiter.

Der Titel lautet **Empfohlene Lackierungen** (empfohlene Lackierungen), und die Zeile darunter – **Installieren öffnet den Eintrag auf overtake.gg — der Auto-Download kommt später** – ist die ehrliche Zusammenfassung des Bildschirms. Er tut zwei Dinge: Er weist dich auf lohnende Pakete hin, und er entpackt ein bereits heruntergeladenes in dein Spiel. Das Raster ist eine von uns gepflegte Auswahl, keine Suche über alles je Veröffentlichte.

Nichts hier kostet Credits. Während die Liste gelesen wird, steht **Lädt…** in der Mitte des Bildschirms.

## Eine Karte lesen

Jede Karte ist ein Paket.

Das Bild zeigt ein Auto aus diesem Paket, und nicht immer das prominenteste. Ausgewählt wird es unter den Autos, die das Paket abdeckt, bevorzugt eines, für das auf deinem PC ein Foto vorliegt; Safety-, Pace- und Medical-Cars werden übersprungen, solange irgendein anderes Auto zur Verfügung steht – deshalb wirbt ein Paket, das eines davon mitbringt, nicht damit. Oben links steht die Klasse in Großbuchstaben – **GT3 GEN 2**, **LMDH**, **F-RETRO GEN 1** – mit angehängtem **+1**, wenn das Paket eine zweite Klasse abdeckt.

Unter dem Bild: der Titel, dann wie viele Lackierungen es enthält und wer es gemacht hat, als **36 liveries · by {author}**. Eine Ressource, die eine einzelne Lackierung statt eines Pakets ist, zeigt anstelle der Anzahl **einzelne Lackierung**.

Darunter eine Reihe von Chips. Ein Paket über mehrere Klassen bekommt je Klasse einen Chip. Dann die Saison, meist ein Jahr und manchmal eine Spanne wie **1997-1998**; ein Satz, der nicht an eine Saison oder gar nicht an die Wirklichkeit gebunden ist, trägt dort stattdessen ein Wort.

Der untere Streifen der Karte:

| Was du siehst | Was es bedeutet |
|---|---|
| **INSTALLIEREN ↗** | Dein Spiel hat es nicht. Die Schaltfläche öffnet den Eintrag des Pakets auf overtake.gg, wo du die Datei selbst herunterlädst. |
| **GEÖFFNET ✓** | Du hast diese Schaltfläche bei diesem Besuch bereits geklickt. Es ist eine Erinnerung, kein Zustand – verlässt du den Reiter, steht dort wieder **INSTALLIEREN ↗**. |
| **28/28** und **INSTALLIERT** | Dein Spiel hat dieses Paket. Die grüne Zahl sagt, wie viele seiner Lackierungen gefunden wurden, gegen die Zahl, die es enthält. |
| **KEINE VORSCHAU** über einer Raute | Für dieses Auto existiert auf deinem PC kein Foto. Mit dem Paket ist alles in Ordnung; nur das Bild fehlt. |

## Ein Paket finden

Das Suchfeld, **Lackierungen, Teams, Serien suchen…**, durchsucht Pakettitel, Autor und Klasse. Tipp `gt3`, und jedes GT3-Paket meldet sich.

Die Schaltflächen daneben filtern nach Klasse: **ALL**, dann eine Schaltfläche je Klasse, die in der Liste vorkommt. Rechts zählt **{shown} of {total}**, was auf dem Bildschirm ist, gegen das, was die Filter übrig gelassen haben. **Keine Ergebnisse** ersetzt das Raster, wenn nichts passt, und unter dem Raster erscheint eine Schaltfläche **Mehr laden**, wenn die gefilterte Liste länger ist als eine Seite.

Pakete, die dein Spiel bereits hat, werden nach oben sortiert; der Rest folgt nach Titel.

## An die Datei kommen

Die App lädt noch nichts für dich herunter. **INSTALLIEREN ↗** öffnet den Eintrag des Pakets auf overtake.gg in deinem Browser, und das Archiv holst du dir dort von Hand.

## Installieren

Das Band unter dem Titel lautet **Zieh ein Skin-Paket (.zip / .rar / .7z) hierher, um es zu installieren**, und darunter: **Du kannst die Datei an jeder Stelle in diesem Fenster ablegen**. Diese zweite Zeile ist wörtlich gemeint: Solange du auf diesem Reiter bist, funktioniert jede Stelle des Fensters. Zieh die Datei darüber, und das Band leuchtet auf und wechselt zu **Ablegen zum Installieren**. Lass jeweils nur eine Datei fallen – ziehst du mehrere auf einmal hinein, wird nur die erste gelesen, und während eine Installation läuft, wird ein neuer Ablegevorgang ignoriert.

Ein Feld übernimmt den Bildschirm, überschrieben mit **Skin-Paket installieren**:

1. **Paket wird analysiert…**, während das Archiv in einen temporären Ordner entpackt wird. In dein Spiel wurde noch nichts geschrieben.
2. **{n} cars in this pack**, dann eine Zeile je Auto mit **{n} liveries** daneben. Die Zeilen verwenden die spieleigenen Namen der Autos, etwa `bmw_m4_gt3` – so prüfst du, ob das Paket das Auto abdeckt, das du wolltest.
3. Bringt das Archiv außerdem KI-Fahrer mit: **Dieses Paket bringt auch KI-Fahrer mit — es werden nur die Skins installiert; deine Karriere verwaltet die Fahrer.**
4. **Installieren** schreibt es. **Abbrechen** oder ein Klick außerhalb des Feldes verwirft es – nicht jedoch, während es arbeitet.
5. **Installing {n} cars…**, dann **Installiert · AMS2 neu starten, um es zu sehen** in Grün, am rechten Ende des Ablegebands.

Kopiert werden die Auto-Ordner unter dem `Overrides`-Zweig des Archivs, in den Ordner `Vehicles\Textures\CustomLiveries\Overrides` deiner AMS2-Installation, ein Ordner je Auto. Alles, was das Archiv außerhalb dieses Zweigs mitbringt, bleibt im Archiv – Readmes, Bildschirmfotos und vor allem die paketeigenen KI-Fahrerdateien, die mit den Startfeldern deiner Karriere in Konflikt geraten würden. Jede Installation wird ins Aktivitätsprotokoll geschrieben und taucht damit in einem Fehlerbericht auf: **Einstellungen** → **Support** → **Aktivitätsprotokoll** → **Log ansehen**.

**Installieren** erscheint nur, wenn das Archiv wie ein Lackierungspaket aussieht. Andernfalls sagt das Feld es, und dein einziger Ausweg ist **Abbrechen**.

Zum Entpacken wird 7-Zip gebraucht. Die App bringt eine Kopie mit und greift ersatzweise auf eine bereits auf deinem PC vorhandene zurück. Ist keines von beidem da, bekommst du **Zum Entpacken der Datei wird 7-Zip benötigt, und es wurde auf diesem PC nicht gefunden. Installiere es und zieh das Paket erneut hierher.**, mit einer Schaltfläche **7-Zip holen**, die die Downloadseite im Browser öffnet. Es wurde nichts geschrieben; zieh das Paket erneut hinein, sobald du es hast.

## Spiel neu starten, dann noch einmal hinsehen

Automobilista 2 liest Lackierungen beim Start, und der Mod tut es auch. Installierst du ein Paket mitten in einer Sitzung, hat das laufende Spiel es nicht gesehen. Mehr sagt **Installiert · AMS2 neu starten, um es zu sehen** nicht.

Starte das Spiel erneut, und drei Dinge kommen zusammen: Die Autos tragen auf der Strecke die neue Lackierung, die Karte hier wird mit ihrem Zähler zu **INSTALLIERT**, und die echten Fotos beginnen die Werksfotos zu ersetzen. Diese Fotos werden im Hintergrund aus den Vorschaubildern des Pakets gebaut, sobald sich die App wieder mit dem Spiel verbindet, und die Bildschirme wechseln von selbst: die Karte hier, die **Garage**, die Auswahl **Lackierung** vor dem Rennen, die **Erinnerungen**. Cockpit-Karten im **Paddock** zeichnen weiterhin die Werkslackierung; dort ist nur das Bild veraltet, Auto und Cockpit dahinter sind die richtigen.

Eine Lackierung, deren Override kein Vorschaubild angibt, hat für die App nichts zu zeichnen und behält daher das Werksfoto, während das Auto auf der Strecke deine trägt.

## Was ein Paket ändert und was nicht

Es ändert das Aussehen von Autos. Mehr nicht.

Auf der Strecke übernimmt das Feld die echten Namen, die diese Lackierungen tragen, und jeder Fahrer landet in dem Auto mit seinem Namen, kein Fahrer mehr in den Farben eines Rivalenteams, nur weil dort zufällig der Werks-Slot saß. Ausnahme sind Fahrer, die deine Karriere schon versetzt hat: Sobald ein Wechsel jemanden in ein Cockpit setzt, behält er dessen Auto, weil genau dieser Transfer das ist, was du sehen sollst.

Es benennt keine Teams um, ändert nicht, wer neben dir startet, fügt keine Autos oder Lackierungen hinzu oder entfernt welche, und rührt deine Credits, dein Rating und deine Reputationspunkte nicht an. Die letzten beiden sind das Paar, das die App leicht verwechselbar macht: Die vierstellige Zahl neben **RATING** oben rechts ist dein **Rating**, und Reputationspunkte werden als **REP** angezeigt — [Glossar](DE-Glossary) stellt die beiden Zahlen nebeneinander.

Pakete, die du von Hand außerhalb dieses Bildschirms installiert hast, zählen genauso. Der Mod liest den Lackierungsordner des Spiels, nicht diesen Katalog, also taucht alles, was dort liegt, in den Fotos und in den Namen im Feld auf. Nur eine Karte hier lässt es nicht aufleuchten, weil es dafür womöglich gar keine Karte gibt. [Lackierungen und Skin-Packs](DE-Skins-And-Liveries) behandelt deine eigenen Lackierungen und was eine Lackierung innerhalb deiner Karriere ist.

## Was das Abzeichen INSTALLED tatsächlich prüft

Es ist bewusst streng. Ein Paket gilt nur dann als vorhanden, wenn die Lackierungen in deinem Spiel genau die Namen tragen, die dieses Paket ausliefert, und genau auf den Plätzen, auf denen es sie ausliefert. Deshalb kann die Zählung **19/28** lauten: neunzehn seiner Lackierungen liegen richtig, neun nicht – meist, weil ein späteres Paket für dasselbe Auto einen Teil davon überschrieben hat.

Zwei Pakete für dasselbe Auto teilen sich oft ein paar Namen – derselbe Fahrer, dieselbe Nummer, zwei Saisons auseinander. Ein geteilter Name wird dem der beiden zugerechnet, das mehr der tatsächlich in deinem Spiel liegenden Lackierungen trifft, also dem, das du installiert hast; das andere bleibt ohne Anspruch und ohne Abzeichen. Deshalb bringt die Installation eines Pakets von 2025 das von 2024 nicht zum Leuchten.

Lies die Zählung, nicht das Abzeichen. **19/28** sagt dir genau, wie weit das Paket gekommen ist.

## Ein Paket entfernen

Von Hand installierte Pakete erscheinen unter **Skins** bei **Installierte Pakete**, mit einem Knopf zum Entfernen. Das Entfernen bringt die vom Paket ersetzten Dateien nicht zurück. Du kannst auch den Ordner des Autos aus `Vehicles\Textures\CustomLiveries\Overrides` in deiner AMS2-Installation löschen und das Spiel neu starten.

**Originale wiederherstellen**, unten links auf dem Bildschirm mit der Schaltfläche **Spielen**, ist etwas anderes. Es gibt dir deine eigenen KI-Startfelddateien zurück und entfernt die, die der Mod schreibt. Installierte Lackierungen rührt es nicht an.

## Wenn etwas seltsam aussieht

- **„Ich habe ein Paket installiert, und die Autos sehen gleich aus"** - Automobilista 2 liest die Lackierungen beim Start. Schließ das Spiel und starte es mit **Spielen** neu.
- **„Ich habe neu gestartet, und die Karte sagt immer noch nicht INSTALLED“** – die Lackierungen in deinem Spiel tragen nicht die Namen, die dieses Paket ausliefert. Prüf, ob du das richtige Archiv abgelegt hast und ob nicht ein zweites Paket für dasselbe Auto darübergegangen ist.
- **„Es sagt 12/31 statt 31/31“** – nur ein Teil der Lackierungen dieses Pakets liegt richtig. Die übliche Ursache ist ein danach installiertes weiteres Paket für dasselbe Auto.
- **„Ich habe zwei Pakete für ein Auto, und nur eines sagt INSTALLED“** – das Abzeichen geht an das, das mehr deiner Lackierungen trifft. Das ist das, welches dein Spiel benutzt.
- **„Es sagt, die Datei sehe nicht nach einem AMS2-Lackierungspaket aus“** – darin steckt kein `Overrides`-Zweig. Manche Downloads sind ein Readme oder eine Anleitung, und manche verpacken ein zweites Archiv darin; entpack dieses selbst und leg die innere Datei ab.
- **„Unpacking the file needs 7-Zip“** – drück **7-Zip holen**, installier es und zieh das Paket erneut hinein. In dein Spiel wurde nichts geschrieben.
- **„Couldn't install: game install path not configured“** – die App weiß nicht, wo AMS2 liegt. Dieser Ordner wird einmal ausgewählt, im Assistenten beim ersten Start. Siehe [Die Verbindung mit AMS2](DE-Linking-With-AMS2).
- **„Ich habe die Datei abgelegt, und nichts ist passiert“** – es muss eine **.zip**, **.rar** oder **.7z** sein, und du musst auf dem Reiter **Skins** stehen. Andere Reiter horchen nicht darauf.
- **„Die Karte sagt NO PREVIEW“** – für dieses Auto existiert auf deinem PC kein Foto. **Einstellungen** → **Spiel-Assets** → **Neu generieren** baut die fehlenden aus deiner eigenen AMS2-Installation. Ist das Auto ein DLC, das dir nicht gehört, gibt es nichts, woraus gebaut werden könnte: siehe [DLC und fehlende Inhalte](DE-DLC-And-Missing-Content).
- **„Die Karte zeigt ein Auto, das nicht im Titel steht“** – das Foto ist ein Auto aus dem Paket, ausgewählt, weil es ein Bild hat. Öffne den Eintrag des Pakets, um den ganzen Satz zu sehen.
- **„Der Jahres-Chip sagt varios oder ficticio“** – das Paket ist nicht an eine Saison gebunden: mehrere Jahre („varios“) oder erfundene Lackierungen („ficticio“). Der Katalog führt diese beiden Wörter unübersetzt.
- **„Das ganze Raster sagt No results, und ich habe nichts eingetippt“** – der Katalog wurde nicht geladen. Drück **ALL**, um den Klassenfilter zu leeren; bleibt es leer, meld es mit dem Protokoll aus **Einstellungen** → **Support**.
- **„Die Tutorial-Sprechblase sagt, ich könne hier Lackierungen kaufen“** – die Sprechblase **Katalog** ist falsch; auf diesem Bildschirm wird nichts gekauft. Zu wählen, welche Lackierung dein Auto trägt, ist kostenlos und geschieht auf dem Vorstartbildschirm. Credits kostet dort das Auto. Siehe [Der Vorstartbildschirm](DE-Pre-Race).
- **„Die Zeile sagt SETTINGS · CONTENT, aber ich bin nicht in Settings“** – veraltete Beschriftung. Dieser Bildschirm lag früher dort.
- **„Meine Rivalen kamen nach der Installation eines Pakets mit generischen Namen heraus“** – das Paket hat Plätze umbenannt, auf die sich das Startfeld verlassen hat, und das Spiel hat den Feldeintrag dieses Autos kommentarlos verworfen. Was dagegen zu tun ist, steht in [Gegner und Startfelder](DE-Rivals-And-Grids).

## Siehe auch

- [Lackierungen und Skin-Packs](DE-Skins-And-Liveries)
- [Garage](DE-Garage)
- [Der Vorstartbildschirm](DE-Pre-Race)
- [Gegner und Startfelder](DE-Rivals-And-Grids)
- [Glossar](DE-Glossary)
- [Settings](DE-Settings)
- [Die Verbindung mit AMS2](DE-Linking-With-AMS2)
- [DLC und fehlende Inhalte](DE-DLC-And-Missing-Content)

---

[English](Skins) · [Español](ES-Skins) · [Português](PT-Skins) · [Italiano](IT-Skins) · **Deutsch** · [Français](FR-Skins) · [Русский](RU-Skins) · [한국어](KO-Skins)

_Zero to Apex 0.8.3 - page reviewed 2026-12-22._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
