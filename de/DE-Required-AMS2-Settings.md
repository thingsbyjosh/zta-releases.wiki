# Erforderliche AMS2-Einstellungen

Zwei Einstellungen in Automobilista 2 müssen stimmen, bevor eine Karriere funktioniert: Shared Memory und der Fenstermodus. Der Rest dieser Seite behandelt die Renneinstellungen, die der Mod für dich ins Spiel schreibt, und was im Spiel sie überstimmen kann.

## Shared Memory

Öffne in AMS2 **Options** → **System** und stell **Shared Memory** auf **Project CARS 2** (keinen anderen Wert). Die App warnt dich auch, wenn ein anderes Programm diesen Kanal angelegt hat, aber nichts ihn füllt. Starte dann das Spiel neu: Es öffnet den Kanal nur beim Start, der Neustart gehört also zur Einstellung.

Über diesen Kanal sieht der Mod deinem Rennen zu. Ohne ihn sieht er nie den Start der Session und nie, wie du über die Linie fährst, und das Rennen wird nicht gewertet: kein Ergebnis, kein Preisgeld, keine XP, keine Meisterschaftspunkte. Gefahren hast du es trotzdem. Es zählt nur nicht.

Gesagt wird es dir an drei Stellen, und alle drei sagen dasselbe:

- In der App, als bernsteinfarbenes Banner quer über den oberen Rand: **Shared Memory in AMS2 deaktiviert**, mit dem genauen Pfad darin. Die App weiß es erst, wenn sie mit einem laufenden AMS2 verbunden ist, das Banner erscheint also nach dem Verbinden, nicht vorher. **Ausblenden** blendet es aus, solange die App geöffnet bleibt, und es kommt so lange wieder, bis die Einstellung steht.
- Im Spiel, bevor du auf Start drückst, färbt sich die Pille am oberen Rand bernsteinfarben: **SHARED MEMORY OFF** – *This race will NOT be scored: the mod cannot see it start or finish.* Diese schlägt jede andere Meldung, die diese Pille zeigen kann, denn sie ist die einzige, die das ganze Rennen sinnlos macht.
- In VR dieselbe Warnung in Bernstein auf dem Panel im Headset, mit dem Pfad darunter: *AMS2 > Options > System > Shared Memory = "Project CARS 2", then restart the game*.

Werden Rennen auch danach nicht gewertet, öffne **Log ansehen**, auf dem Bildschirm **Spielen** oder unter **Einstellungen** → **Support**. Die gesuchte Zeile sagt, dass die Engine so und so viele Sekunden lang den Shared Memory von Automobilista 2 nicht lesen konnte, während dein Karriererennen lief, das Rennen also nicht gewertet werden kann. Sie endet mit der Bitte, das Log zu schicken, und genau das solltest du tun: Die Einstellung ist bereits an, und dieser Fehler wird noch gesucht. [Einen Fehler melden](DE-Reporting-A-Bug) erklärt, wohin du es schickst.

## Randlos, nicht Vollbild

AMS2 muss im randlosen Fenstermodus laufen. Nicht im Vollbild, nicht im einfachen Fenster.

Der Assistent beim ersten Start prüft das in **Step 3 of 5**, **Anzeigeanforderung**: *Die App deckt das Spielfenster im Verwaltungsmodus ab, daher muss AMS2 im Borderless-Modus laufen.* Ist es bereits eingestellt, bekommst du ein grünes **Borderless ist aktiviert.** und der Schritt ist erledigt. Ist es das nicht, bekommst du **AMS2 läuft nicht im Borderless-Modus.** und zwei Knöpfe:

- **Für mich beheben** schreibt die Einstellung, ohne dass du das Spiel öffnest, und kopiert vorher die Anzeigekonfigurationsdatei des Spiels (`graphicsconfigdx11.xml`, in deinem Automobilista-2-Dokumentenordner) als `.bak` daneben. AMS2 muss geschlossen sein: Bei laufendem Spiel ist der Knopf ausgegraut und eine bernsteinfarbene Zeile sagt **Schließe zuerst AMS2, damit ich die Anzeigekonfiguration bearbeiten kann.**
- **Erneut prüfen** liest die Datei erneut, für den Fall, dass du die Einstellung lieber selbst in den Anzeigeoptionen des Spiels vornimmst.

**Fortfahren** bleibt aus, bis dieser Schritt grün ist. Neben dem Finden deines Spiels ist er das Einzige im Assistenten, das du nicht überspringen kannst.

Und das ist der Grund. Im Verwaltungsmodus verdeckt die App das Spielfenster, und wenn du auf Race drückst, tritt sie zur Seite: Sie minimiert sich, holt AMS2 nach vorn und kommt nach dem Rennen von selbst zurück. Das ist **Automatischer Fokuswechsel**, unter **Einstellungen** → **App-Einstellungen**. Ein Fenster, das das Spiel exklusiv besitzt, lässt sich nicht verdecken, und der Fokus lässt sich ihm nicht sauber zurückgeben. Das übliche Symptom, wenn das schiefgeht, ist kein Absturz: Der Fokus springt zwischen den beiden Fenstern hin und her, und der Mauszeiger rutscht dir ein paar Sekunden nach der Rückkehr aus dem Spiel heraus.

Die Prüfung läuft einmal, im Assistenten. Stellst du AMS2 Monate später wieder auf Vollbild, sagt dir nichts in der App etwas davon – du merkst es am Mauszeiger.

Es gibt keinen Vollbildmodus und keine Möglichkeit, die Anforderung abzuschalten: Sowohl das Verdecken des Spielfensters als auch die Rückgabe des Fokus hängen daran.

Was die App nicht tut, ist während der Fahrt über dem Spiel zu liegen. Mit **Automatischer Fokuswechsel** auf **Automatisch**, so wie sie ausgeliefert wird, ist sie vom Start eines Rennens an minimiert, bis AMS2 wieder in seinem Menü ist. Auf **Manuell** – und in VR mit eingeschaltetem **VR-Overlay-Panel** – überlässt sie dir die Fenster, mit den Bedienelementen oben rechts.

## Was der Mod mit deinem Custom Race macht

Jedes Rennen, das du startest, wird in das Custom Race von AMS2 geschrieben. Die App läuft dafür die Menüs des Spiels durch und füllt diesen Bildschirm aus.

Du siehst dabei zu. Zuerst **Kurz die Hände weg**: *Wir gehen jetzt durch die Menüs von Automobilista 2 und schreiben dein Rennen in Custom Race. Solange das läuft, kann das Spiel unsere Klicks nicht von deinen unterscheiden – gib uns ein paar Sekunden.* Und die Regel, die dazugehört: *Berühre weder Maus noch Tastatur noch Lenkrad, bis ALLES BEREIT auf dem Bildschirm steht. Ein Klick von dir landet im selben Menü und macht rückgängig, was wir gerade geschrieben haben.*

Dann zeigt das Spiel **Setting up your race…** über einer Liste dessen, was gerade hineingeht: **RACE**, **Rivalen**, **KI-Schwierigkeit**, **Wetter**, **Startzeit**, **START**, **Boxenregeln** und **PRACTICE / QUALI**. Ein Feld, das du auf **Übernommen** gestellt hast, steht ebenfalls in der Liste, mit **Your setup** als Wert, damit du siehst, dass es absichtlich unangetastet blieb. Wenn sich diese Abdeckung hebt, sagt dir die Pille, wie es gelaufen ist:

- **ALL SET** – *Your race is configured. Some of it will not show here until the race loads, so do not worry if something looks wrong: leave it and hit Start.* Nimm das wörtlich. Etliche Werte erscheinen erst auf dem Custom-Race-Bildschirm, wenn das Rennen lädt, und sie von Hand zu korrigieren ist genau der Weg, auf dem ein Rennen, das in Ordnung war, kaputtgeht.
- **CHECK THE SETUP** – *We could not apply everything. Check this before hitting Start:*, gefolgt von den Gruppen, die nicht angekommen sind. Sie sind genauso benannt wie auf der Abdeckung, plus zwei, die die Abdeckung nie auflistet, weil sie keine Einstellungen sind: **CAR** und **TRACK**. Steht eines von beiden in dieser Zeile, ist das Rennen nicht das, das dein Kalender behauptet.

**Automatische Rennmultiplikatoren**, unter **Einstellungen** → **Rennkonfiguration**, hat eine Zeile für **Reifenverschleiß** und eine für **Kraftstoffverbrauch** (Spritverbrauch), jeweils auf **An** oder **Übernommen**. Ein Aus gibt es nicht: **An** skaliert Verschleiß und Verbrauch bei kürzeren Rennen hoch, damit Strategie weiterhin zählt, die volle Distanz bleibt, wie sie ist, und **Übernommen** schreibt gar nichts, sodass dein eigener Custom-Race-Wert gilt. Beide Zeilen enden gleich: *Either way your global setting is restored after each race.*

Eines noch für danach: Wenn du als Nächstes online gehst, schließe zuerst die App und starte das Spiel neu.

## Presets, und was Inherited wirklich erbt

Zwei Dinge können die Renneinstellungen anstelle des Mods bestimmen, und beide sehen so aus, als würde sich der Mod danebenbenehmen.

**Die Presets des Spiels selbst.** Ein Preset filtert die Streckenliste und schreibt eigene Regeln ins Custom Race – in denselben Bildschirm, in den wir schreiben. Im Spiel ist es leicht zu erkennen: Ist eines aktiv, ist die Liste der Austragungsorte auf dem Streckenbildschirm kurz, und unter dem Streckenfoto sitzen neben dem Knopf für die Kursauswahl zwei zusätzliche Knöpfe, einer für die Standardstrecken des Presets und einer, der den Preset-Filter abschaltet. Schalte diesen Filter ab, bevor du aus der App ein Rennen startest. Wenn ein Rennen mit einer Regel oder einer Strecke hochkommt, die du nicht gewählt hast, sieh zuerst hier nach.

**Geerbte Felder.** Unter **Einstellungen** → **Rennkonfiguration** entscheidet der Block **Automatisch oder Übernommen** Feld für Feld, wer zuständig ist: *Pro Feld: Automatisch = der Karrieremodus legt es für dich fest; Übernommen = wir lassen es unangetastet, und deine eigene Custom-Race-Konfiguration gilt.* Die Felder sind **Startzeit**, **Zeitverlauf**, **Startart**, **Boxenregeln**, **KI-Schwierigkeit** und **Training & Qualifying**. Der Hinweis unter dem Block ist der Teil, den man überliest: *Gilt für Kalenderrennen. Das Kalibrierungsrennen, Vertragsproben und Sonderevents nutzen immer ihre eigene Konfiguration. Übernommen bedeutet: Das Spiel behält, was zuletzt in Custom Race für dieses Feld eingestellt war.* Dieser letzte Satz schließt ein, was ein Preset dort hinterlassen hat, als du es zuletzt benutzt hast. Bring ein Preset und ein paar geerbte Felder zusammen, und deine Rennen kommen mit fremden Regeln heraus.

Ein Feld hat seine eigene Ausnahme. **KI-Schwierigkeit** auf **Übernommen** gibt die KI-Stärke überall dem Spiel zurück, nur bei einem Rennen nicht: *Gate qualifiers still force maximum AI* – das ist der Lauf mit dem Abzeichen **SUPERLIZENZ-TEST**, der auf Maximum läuft, ganz gleich, was du eingestellt hast.

Das Wetter steht nicht in diesem Block. Es hat sein eigenes Bedienelement im Abschnitt **Wetter** desselben Bildschirms: **Wetterquelle**, wobei **Übernommen** stehen lässt, was du im Custom Race eingestellt hast, **Zufällig** das Spiel würfeln lässt und **Deine Auswahl** einen Verlauf aus dem Wetter baut, das du angehakt hast.

## Das Safety Car

**Einstellungen** → **Rennkonfiguration**, im Block **Automatische Rennmultiplikatoren**: **Safety-Car / Full Course Yellow**, mit **An**, **Aus** und **Übernommen**. Voreingestellt ist **An**.

**An** erzwingt die Regel für jedes Rennen, das die App startet: Nach einem Zwischenfall auf der Strecke kann eine Full Course Yellow ausgerufen werden. Scharf ist nicht dasselbe wie garantiert – das Spiel entscheidet weiterhin, ob ein Zwischenfall eine verdient, ein sauberer Nachmittag sieht also schlicht keine. **Aus** erzwingt sie überall aus. **Übernommen** schreibt die Regel gar nicht, es läuft also, was in deinem eigenen Custom Race steht, und ein Preset zählt hier als dein eigenes.

Wenn du das Safety Car also in jedem Rennen verfügbar haben willst, ist **An** die ganze Antwort, und du musst im Spiel selbst nichts anfassen. Wenn du nie eines siehst, lies zuerst diese Zeile: Auf **Übernommen** fragt der Mod gar nicht danach.

## KI-Aggression unter AMS2 1.7.0

AMS2 1.7.0 teilt die KI-Aggression in „vs AI" und „vs player". Die App schreibt in beide denselben Wert und prüft beide vor dem Rennen.

## VR-Starts lesen eine andere Anzeigekonfiguration

Randlos ist eine Einstellung für den flachen Bildschirm. Der Assistent liest und schreibt die Anzeigekonfiguration, die das Spiel für sein Desktop-Fenster benutzt, und das ist die einzige, die er anfasst. Startest du über **SteamVR**, über **Oculus VR** oder per **In Steam wählen** in den OpenXR-Modus von AMS2, baut das Spiel sein Fenster aus seinen eigenen VR-Anzeigeeinstellungen, die die App weder liest noch repariert. Ein grüner Haken im Assistenten ist kein Versprechen über dieses Fenster.

Wichtig ist das, weil ein Rennen so aufgebaut wird: Der Mod steuert die Spielmenüs im Desktop-Fenster. Ist dieses Fenster minimiert, hinter etwas anderem versteckt oder wird es gar nicht erst gezeichnet, kommen die Schreibvorgänge nur halb an – und das erreicht dich als **CHECK THE SETUP** mit einer Liste von Gruppen oder als Rennen mit falschem Auto oder falscher Strecke. Halte den Desktop-Spiegel von AMS2 auf dem Bildschirm, während der Aufbau läuft, und warte auf **ALL SET**, bevor du irgendetwas anfasst.

Shared Memory ist in VR genau dieselbe Anforderung, und die Warnung dazu erscheint auf dem Panel im Headset.

## Wenn der Mod im Spiel überhaupt nicht zeichnen kann

Wenn die Abdeckung und die Pille nie erscheinen – kein **Setting up your race…**, kein **ALL SET** –, hängt etwas anderes im Renderer des Spiels und das Ingame-Overlay wird nie gezeichnet.

Der bekannte Fall ist NVIDIAs Smooth Motion: In der NVIDIA App unter **Graphics** → **Automobilista 2** → **Smooth Motion** abschalten und danach das Spiel neu starten. Aufnahme- und Streaming-Overlays, die sich in DirectX einhaken, können dasselbe anrichten.

Du musst nicht raten, welches Programm es ist. **Einstellungen** → **Support** → **Log ansehen** benennt es.

## Wofür AMS2 neu gestartet werden muss

- Shared Memory einschalten.
- Die Reparatur des randlosen Modus, die bei geschlossenem Spiel geschrieben wird.
- Smooth Motion abschalten.
- Eine Änderung an **Max. Autos auf der Strecke**, unter **Einstellungen** → **Leistung**: *Neues Limit gespeichert. AMS2 liest es beim Start – ist das Spiel gerade offen, starte es neu, um mit diesem Limit zu fahren.*
- **Die Aufstellungen auf der Strecke sind veraltet**, nur falls es erscheint: Normalerweise lädt die App die Aufstellungen ohne Neustart neu und fragt dich nur, wenn das scheitert. **AMS2 jetzt neu starten** erledigt es für dich.

## Wenn etwas seltsam aussieht

- **„Ich bin das Rennen zu Ende gefahren und es hat nie gezählt"** – Shared Memory. Bevor du auf Start gedrückt hast, hätte die Pille im Spiel **SHARED MEMORY OFF** angezeigt. Stelle es in AMS2 ein und starte das Spiel neu.
- **„Auf der Pille steht CHECK THE SETUP"** – lies die unterste Zeile der Pille: Sie benennt die Gruppen, die nicht angekommen sind. Ein im Custom Race aktives Preset und, in VR, ein Desktop-Fenster, das nicht auf dem Bildschirm liegt, sind die zwei üblichen Gründe.
- **„Die Maus rutscht nach ein paar Sekunden immer wieder aus dem Spielfenster"** – AMS2 läuft nicht randlos.
- **„Der Assistent lässt mich nicht weiter"** – **Anzeigeanforderung** ist nicht grün. Schließe AMS2 und drücke **Für mich beheben**; der Schritt wird auf der Stelle grün. **Erneut prüfen** ist für den Fall gedacht, dass du es stattdessen selbst im Spiel eingestellt hast.
- **„Das Rennen startete mit einer Strecke oder einer Regel, die ich nicht gewählt habe"** – ein im Spiel eingeschalteter Preset-Filter, oder dieses Feld steht in **Einstellungen** → **Rennkonfiguration** auf **Übernommen**.
- **„Ich bekomme nie ein Safety Car"** – prüfe **Safety-Car / Full Course Yellow**. Auf **Übernommen** entscheidet der Wert des Spiels; **An** macht es für jedes Rennen scharf, wobei das Spiel weiterhin beurteilen muss, ob ein Zwischenfall eines wert ist.
- **„Im Spiel taucht nichts auf: keine Abdeckung, keine Pille"** – etwas umklammert den Renderer. **Einstellungen** → **Support** → **Log ansehen** benennt es.
- **„Ich habe randlos eingestellt, aber in VR startet das Spiel trotzdem im Vollbild"** – VR-Starts lesen ihre eigenen Anzeigeeinstellungen, die der Assistent nicht anfasst.
- **„Randlos kostet mich Bilder pro Sekunde gegenüber Vollbild"** – randlos ist Pflicht, und einen Vollbildmodus gibt es nicht. Auf **Automatisch** ist die App das ganze Rennen über minimiert, sie zeichnet während der Fahrt also nicht über das Spiel. Der Hebel, den du hast, ist **Einstellungen** → **Leistung** → **Max. Autos auf der Strecke**.

## Siehe auch

- [Installation](DE-Installing)
- [Die Verbindung mit AMS2](DE-Linking-With-AMS2)
- [Der Vorstartbildschirm](DE-Pre-Race)
- [Einen Fehler melden](DE-Reporting-A-Bug)
- [Settings](DE-Settings)
- [Wetter und Rennformat](DE-Weather-And-Race-Format)
- [Im VR spielen](DE-Playing-In-VR)
- [Fehlersuche im VR](DE-VR-Troubleshooting)
- [Fehlersuche](DE-Troubleshooting)
- [Bekannte Grenzen](DE-Known-Limitations)

---

[English](Required-AMS2-Settings) · [Español](ES-Required-AMS2-Settings) · [Português](PT-Required-AMS2-Settings) · [Italiano](IT-Required-AMS2-Settings) · **Deutsch** · [Français](FR-Required-AMS2-Settings) · [Русский](RU-Required-AMS2-Settings) · [한국어](KO-Required-AMS2-Settings)

_Zero to Apex 0.8.3 - page reviewed 2026-12-22._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
