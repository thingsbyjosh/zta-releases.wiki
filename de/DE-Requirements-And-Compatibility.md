# Voraussetzungen und Kompatibilität

Was Zero to Apex auf deinem PC braucht, gegen welche Versionen von Automobilista 2 es geprüft ist und was es tut, wenn dein Aufbau keiner ist, den es kennt.

## Was du brauchst

| | |
|---|---|
| Windows 10 oder 11, 64 Bit | Die App ist ein Windows-Programm. Es gibt keine Version für Linux oder macOS. |
| Automobilista 2 über Steam gekauft und installiert | Der Knopf **Spielen** startet das Spiel über Steam, also muss Steam installiert sein und AMS2 starten können. |
| Das Spiel mindestens einmal gestartet | AMS2 legt seinen Benutzerordner erst beim ersten Start an, und die App liest deine Anzeigeeinstellungen von dort. |
| Rund 10 GB frei auf dem Laufwerk, auf dem Windows seine temporären Dateien ablegt, und rund 450 MB dauerhaft | Beim ersten Start werden Fahrzeugfotos und Streckenkarten aus deiner eigenen Installation erzeugt. Die 10 GB sind vorübergehend und werden am Ende des Schritts automatisch wieder frei. |
| Die .NET-Runtime für 64-Bit-Windows | Nur für diesen Bildschritt. Ohne sie bekommst du eine Meldung mit der Download-Seite, und du kannst den Schritt überspringen und mit Platzhalterbildern spielen. |

Auf Steam muss dein Spiel auf AMS2 1.7.0 sein (siehe unten). Außerdem müssen zwei Einstellungen in AMS2 stimmen: **Shared Memory** auf **Project CARS 2** und rahmenlos. [Erforderliche AMS2-Einstellungen](DE-Required-AMS2-Settings) behandelt beide; der Assistent beim ersten Start prüft die rahmenlose für dich.

Alles, was der Mod tut, ist Einzelspieler. Er schreibt dein Rennen in das spieleigene **Custom Race** und liest das Ergebnis zurück; mit Online-Lobbys hat er nichts zu tun.

Ein Konto brauchst du nicht. **Patreon verbinden** in **Einstellungen** ist nur für Unterstützerfunktionen da. Auch nicht jedes DLC ist nötig: Serien, deren Inhalte dir nicht gehören, zeigen **Erfordert DLC** und bleiben gesperrt, und der Rest der Karriere läuft ohne sie weiter.

## So findet die App dein Spiel

Schritt 2 des Einrichtungsassistenten, **Automobilista 2 wird gesucht**, zeigt zwei Zeilen: **Spielinstallation** (die Spielinstallation) und **Benutzerordner des Spiels** (der Benutzerordner des Spiels). Jede endet mit einem grünen **Gefunden** oder einem roten **Nicht gefunden**, daneben steht **Ordner wählen…**. **Fortfahren** bleibt ausgegraut, bis beide grün sind.

Die Suche kennt nur die beiden Standardordner von Steam auf C:. Wo das *Spiel* liegt, spielt keine Rolle: Eine Steam-Bibliothek auf einer zweiten Platte wird ganz normal gefunden, weil die App deine Bibliotheksliste liest und ihr folgt. Nicht automatisch gefunden wird ein Steam-Client, den du woanders hin verschoben hast – dann kommt **Spielinstallation** als **Nicht gefunden** zurück und du zeigst selbst auf den Ordner. Die beiden Zeilen sind voneinander unabhängig: Der Benutzerordner wird in deinen Dokumenten gesucht, er kann also grün sein, während die Installation rot ist.

Kommt eine Zeile beim automatischen Durchlauf als **Nicht gefunden** zurück, sagt die Zeile darunter, wonach gesucht wurde: **AMS2AVX.exe wurde dort nicht gefunden.** bei der Installation und **graphicsconfigdx11.xml wurde dort nicht gefunden. Starte das Spiel einmal und versuche es erneut.** beim Benutzerordner. Das Zweite bedeutet fast immer ein Spiel, das installiert, aber nie geöffnet wurde. Wählst du danach von Hand einen Ordner und es ist der falsche, zeigt die Zeile den Pfad, den du ausgesucht hast, und bleibt rot.

## Dein Bildschirm

AMS2 muss im randlosen Fenster laufen. Der Assistent begründet das im Schritt **Anzeigeanforderung**: **Die App deckt das Spielfenster im Verwaltungsmodus ab, daher muss AMS2 im Borderless-Modus laufen.** Er liest deine Einstellung und zeigt entweder **Borderless ist aktiviert.** oder **AMS2 läuft nicht im Borderless-Modus.**, und **Fortfahren** leuchtet erst auf, wenn er das Erste liest.

**Für mich beheben** nimmt die Änderung für dich vor und legt eine Kopie der ursprünglichen Anzeigekonfiguration daneben. Dafür muss das Spiel geschlossen sein: Bei geöffnetem AMS2 bekommst du **Schließe zuerst AMS2, damit ich die Anzeigekonfiguration bearbeiten kann.** und der Knopf ist gesperrt. Wenn du die Einstellung lieber in AMS2 selbst änderst, tu das dort und drücke danach **Erneut prüfen**.

An diesem Schritt bleiben typischerweise Triple-Screen-Aufbauten hängen, weil sie üblicherweise in einem Vollbildmodus stehen und der Schritt erst grün wird, wenn er den randlosen Modus liest.

Auflösung und Seitenverhältnis sind ansonsten frei. Triple-Screens, Ultrawides und ungewöhnliche Seitenverhältnisse sind abgedeckt: Wenn der Mod die Spielmenüs durchläuft, um dein Rennen einzurichten, misst er das Band, in dem das Spiel sein Menü tatsächlich zeichnet, statt anzunehmen, dass das Menü den ganzen Bildschirm füllt. Ein breiter Desktop, auf dem AMS2 das Menü mittig mit schwarzen Rändern setzt, funktioniert also genauso wie ein einzelner 16:9-Monitor.

Die App selbst ist ein normales Fenster auf einem deiner Bildschirme. Sie merkt sich, wo du sie hingestellt hast – Position, Größe, Monitor und ob sie maximiert war – und öffnet sich beim nächsten Mal dort; ist dieser Monitor nicht mehr angeschlossen, öffnet sie sich auf einem anderen. Im Verwaltungsmodus geht sie auf dem Bildschirm, auf dem sie steht, in den Vollbildmodus, und der Knopf ❐ oben rechts macht wieder ein Fenster daraus. Diese Wahl bleibt erhalten: Die App kehrt zu dem der beiden Zustände zurück, den du zuletzt gewählt hast.

## Welche AMS2-Versionen funktionieren

Jede Version des Mods wird gegen bestimmte Builds des Spiels geprüft. Zero to Apex 0.8.3 braucht **Automobilista 2 V1.7.0**: die Builds 1.7.0.24 und 1.7.0.25. Bleibst du auf dem Steam-Zweig `previousbuild`, behalt Zero to Apex 0.8.2. Die Liste, die zählt, ist die in der App abgedruckte.

Drückst du **Spielen** auf einer Version, die nicht auf dieser Liste steht, hält die App an, bevor sie irgendetwas startet, und zeigt ein bernsteinfarbenes Feld, **AMS2-Version nicht unterstützt**, das die aus deinem Spiel gelesene Version nennt und die, die diese Mod-Version unterstützt. Du hast zwei Auswege. **Nach einem Mod-Update suchen** sucht nach einem neueren Zero to Apex und wird zu **Jetzt installieren**, wenn es eins gibt. **Trotzdem fortfahren (auf eigenes Risiko)** spielt trotzdem, und das Feld sagt dir, worauf du dich einlässt: Auf einer ungeprüften Version kann das Spiel abstürzen.

Lässt sich die Version gar nicht auslesen, wirst du nicht blockiert und das Spiel startet normal.

Ein zweiter, leiserer Fall: Das Spiel startet und verbindet sich, aber der Mod kann sich an diese Version nicht anhängen. Der **Zentrale** zeigt dann in Bernstein **Safe-Modus: Dieser AMS2-Build wird nicht unterstützt; Spielaktionen sind deaktiviert.** Du kannst dich in deiner Karriere umsehen, aber alles, was das Spiel berührt, funktioniert erst wieder, wenn der Mod nachgezogen hat.

## Grafiktreiber und Overlays

Schiebt ein anderes Programm seine eigene Schicht zwischen AMS2 und deinen Bildschirm, hat das Ingame-Panel des Mods am Ende keinen Platz zum Zeichnen: Die Rennen werden korrekt eingerichtet, aber du siehst im Spiel nichts davon.

Der Mod erkennt diese Umklammerung beim Start des Spiels und schreibt eine Zeile ins Support-Protokoll, die das verantwortliche Programm benennt. Erkennt er NVIDIA Smooth Motion, steht die Lösung gleich in der Zeile: NVIDIA App > Graphics > Automobilista 2 > Smooth Motion aus, dann das Spiel neu starten. Bei allem anderen sagt er dir, du sollst deine Aufnahme- und Overlay-Werkzeuge schließen oder deren DirectX-Hook für AMS2 abschalten und das Spiel neu starten. Das Protokoll liest du über **Einstellungen**, **Support**, **Log ansehen**.

## Arbeitsspeicher

Manche Rechner frieren nach einem Druck auf **Rennen** für längere Zeit ein, während der Speicherverbrauch des Spiels steigt und sonst nichts passiert. Der Schalter dafür sitzt unten links auf dem **Spielen**-Bildschirm: **Wenig RAM (experimentell)**. Sein eigener Hinweistext nennt den Handel: Er verhindert, dass der Mod während des Ladens eine schwere Suche über den gesamten Speicher fährt. Er greift beim nächsten Start des Spiels.

## Zusammenleben mit anderen Mods

Um ins Spiel zu kommen, legt der Mod vor dem Start eine Datei namens `dinput8.dll` in deinen AMS2-Ordner, und das Spiel lädt sie beim Hochfahren. Daraus folgen drei Dinge, die man wissen sollte.

Die Datei wird entfernt, wenn du die App schließt – falls AMS2 noch offen ist, wartet die App eine Weile darauf, dass sich das Spiel beendet, denn Windows löscht keine Datei, die das Spiel geladen hat – und wenn sie dann nicht entfernt werden konnte, wird sie beim nächsten Start der App aufgeräumt. Ein AMS2, das du direkt aus Steam startest, während Zero to Apex geschlossen ist, ist also dein ganz normales, unmodifiziertes Spiel.

Hatte ein anderes Programm eine eigene `dinput8.dll` in deinen AMS2-Ordner gelegt (Lenkrad- und Force-Feedback-Tools tun das), wird sie beiseitegeschoben, nie überschrieben, und kommt zurück, wenn unsere entfernt wird. Solange unsere da ist, reicht der Mod alles an die Datei dieses Programms durch, damit es weiter funktioniert.

Windows liest diese Datei nur beim Start des Spiels. Deshalb bekommst du, wenn du AMS2 selbst startest und danach die App öffnest, die Meldung **AMS2 is running but not linked to the app.**, und aus dem Hauptknopf wird **AMS2 neu starten**. Ein Druck darauf schließt noch nichts: Er erklärt sich zuerst mit **AMS2 ist bereits geöffnet. Windows liest die Overlay-Datei nur beim Start des Spiels, deshalb muss es neu gestartet werden. Ein laufendes Rennen geht dabei verloren.** und wartet auf einen zweiten Druck auf **Ja, schließen und neu starten**.

Der Rest deiner Installation bleibt unangetastet. Der Mod schreibt seine KI-Startfelder in den spieleigenen Ordner für KI-Fahrer und sichert dabei jede Datei, die schon dort lag. **Originale wiederherstellen** gibt sie zurück und löscht, was der Mod geschrieben hat. Der Knopf sitzt unten links auf dem **Spielen**-Bildschirm, neben der Versionsnummer, und braucht zwei Drücke: Beim zweiten steht **Ja, wiederherstellen** darauf. Er funktioniert nur bei geschlossenem Spiel – sonst bekommst du **Schließe zuerst Automobilista 2 — seine Dateien werden benutzt, solange das Spiel läuft.** Der Mod schreibt seine Startfelder beim nächsten Druck auf **Spielen** wieder.

Optionale echte Lackierungen werden in den `Overrides`-Ordner des Spiels installiert, also genau dorthin, wo auch eine manuelle Skin-Installation landet.

## Virenscanner

Sicherheitssoftware interessiert sich manchmal für die oben genannte Datei oder für die App selbst. Wird sie in Quarantäne gesteckt, scheitert **Spielen** mit dem Feld **AMS2-Bridge konnte nicht gestartet werden** und einer Zeile, die benennt, was fehlt, gefolgt von drei Schritten: im Schutzverlauf von Windows-Sicherheit nach einem unter Quarantäne gestellten Zero to Apex sehen, ausschließlich aus der offiziellen Veröffentlichung neu installieren und deren veröffentlichten SHA-256 prüfen, und die Datei bei deinem Sicherheitsanbieter als Fehlalarm melden, falls sie blockiert wurde. Den Bilderzeugungsschritt kann es genauso treffen, und er sagt das auch: **The extraction tool that ships with the app (PCarsTools.exe) is damaged, so it cannot start.**

## Linux, Proton und das Steam Deck

Nicht unterstützt. Veröffentlicht wird ausschließlich ein Windows-Installationsprogramm, und getestet ist ausschließlich Windows 10 oder 11 in 64 Bit. Ein Steam Deck läuft auf demselben Linux-Unterbau und bekommt dieselbe Antwort.

Proton führt Windows-Programme aus, deshalb kommt die Frage immer wieder. Der Haken ist, dass Zero to Apex nicht einfach neben deinem Spiel läuft. Es liest deine Steam-Bibliothek, legt eine Datei in den Spielordner, startet das Spiel über Steam, hängt sich an es an, während es läuft, und liest und schreibt die ganze Zeit über den Benutzerordner des Spiels. Jeder einzelne dieser Punkte überquert die Grenze zwischen App und Spiel, und in einer Kompatibilitätsschicht sind die beiden getrennte Welten, solange sie nicht jemand zusammenlegt. Nichts in der App versucht das zu arrangieren, und kein Teil davon ist dort getestet. Wenn du einen Teil davon zum Laufen bringst, können wir dir bei den Teilen, die nicht laufen, nicht helfen.

## VR

VR wird unterstützt und hat eigene Seiten. Kurz gesagt: Die Zeile auf dem Bildschirm **Spielen** wechselt zwischen **Flach** und **VR**, und unter **VR** wählst du die Laufzeitumgebung: **SteamVR**, **Oculus VR** oder **In Steam wählen** für alles, was Steams eigene Startauswahl braucht. Die schwebende Tafel im Headset funktioniert unter SteamVR und Oculus. OpenComposite (mit VDXR, PimaxXR, WMR oder Metas OpenXR) wird von selbst erkannt, und auch dort erscheint die Tafel im Headset.

## Wenn etwas seltsam aussieht

- **„Es steht Nicht gefunden da, und mein Spiel liegt direkt auf Laufwerk D:"** - das Laufwerk ist nicht das Problem. Die App findet jede Steam-Bibliothek; nur den Steam-Client selbst sucht sie am Standardort. Nimm **Ordner wählen…** in der Zeile **Spielinstallation** und zeig auf den Ordner mit AMS2AVX.exe oder AMS2.exe.
- **„Continue ist ausgegraut und ich komme nicht durch den Assistenten"** – eine der beiden Zeilen im Erkennungsschritt ist nicht grün, oder der Anzeigeschritt hat den randlosen Modus noch nicht gelesen. Beide Schranken sitzen in genau dem Schritt, den du gerade vor dir hast.
- **„Mit drei Bildschirmen startet es nicht"** – Triple-Screens werden unterstützt. Sieh zuerst beim Schritt **Anzeigeanforderung** nach: Solche Aufbauten stehen oft in einem Vollbildmodus, und der Assistent geht erst weiter, wenn er **Borderless ist aktiviert.** liest. Prüfe danach, ob sich das App-Fenster auf einem Bildschirm geöffnet hat, auf den du gerade nicht schaust; es öffnet sich dort, wo du es zuletzt gelassen hast.
- **„AMS2 didn't start in time."** – die App wartet zwei Minuten darauf, dass das Spiel erscheint. Ein Steam, das sich selbst aktualisiert, ein Shader-Neubau oder eine langsame Platte schlagen diese Zeit. Drücke **Spielen** erneut, sobald das Spiel oben ist.
- **„Die gelbe Tafel sagt, meine AMS2-Version wird nicht unterstützt"** - dein Spiel ist nicht auf 1.7.0, oder es wurde vor dem Mod gepatcht. Prüf die genannte Version und dann **Nach einem Mod-Update suchen**. **Trotzdem fortfahren (auf eigenes Risiko)** ist da, falls du das Absturzrisiko annimmst.
- **„Der Hub sagt Safe mode und nichts, was mit dem Spiel zu tun hat, funktioniert"** – der Mod ist verbunden, kann sich an diese AMS2-Version aber nicht anhängen. Gleiche Ursache, gleiche Lösung: den Mod aktualisieren.
- **„Die Erzeugung ist fehlgeschlagen und es geht um .NET"** – das Werkzeug, das die Spieldateien liest, braucht die 64-Bit-.NET-Runtime. Installiere sie und drücke **Erneut versuchen**, oder drücke **Fortfahren** und erzeuge die Bilder später über **Einstellungen**.
- **„Not enough temporary disk space (~10 GB needed during generation)."** – der Platz wird auf dem Laufwerk gebraucht, auf dem Windows seine temporären Dateien hält, also üblicherweise dem, auf dem Windows selbst installiert ist, nicht dem mit dem Spiel.
- **„AMS2 läuft, aber ich sehe den Bildschirm des Mods im Spiel nie"** – wahrscheinlich umklammert etwas den Renderer. Lies zuerst das Support-Protokoll: Es nennt das Programm. NVIDIA Smooth Motion und Vorgaben der NVIDIA App für Automobilista 2 sind der häufige Fall; Aufnahme- und Overlay-Werkzeuge der andere. Schalte den Übeltäter ab und starte das Spiel neu.
- **„Ich habe AMS2 aus Steam gestartet und die App verbindet sich nicht"** – das Spiel liest die Datei des Mods nur beim Start, also muss es neu gestartet werden. Genau das bietet der Knopf an.

## Siehe auch

- [Installation](DE-Installing)
- [Die Verbindung mit AMS2](DE-Linking-With-AMS2)
- [Erforderliche AMS2-Einstellungen](DE-Required-AMS2-Settings)
- [Aktualisieren und deinstallieren](DE-Updating-And-Uninstalling)
- [Im VR spielen](DE-Playing-In-VR)
- [DLC und fehlende Inhalte](DE-DLC-And-Missing-Content)
- [Wo dein Speicherstand liegt](DE-Where-Your-Save-Lives)
- [Versionen und Updates](DE-Versions-And-Updates)
- [Fehlersuche](DE-Troubleshooting)
- [Bekannte Grenzen](DE-Known-Limitations)

---

[English](Requirements-And-Compatibility) · [Español](ES-Requirements-And-Compatibility) · [Português](PT-Requirements-And-Compatibility) · [Italiano](IT-Requirements-And-Compatibility) · **Deutsch** · [Français](FR-Requirements-And-Compatibility) · [Русский](RU-Requirements-And-Compatibility) · [한국어](KO-Requirements-And-Compatibility)

_Zero to Apex 0.8.3 - page reviewed 2026-12-22._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
