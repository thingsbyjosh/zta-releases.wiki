# Erforderliche AMS2-Einstellungen

Zwei Einstellungen in Automobilista 2 müssen stimmen, bevor eine Karriere funktioniert: Shared Memory und der Fenstermodus. Der Rest dieser Seite behandelt die Renneinstellungen, die der Mod für dich ins Spiel schreibt, und was im Spiel sie überstimmen kann.

## Shared Memory

Öffne in AMS2 **Options** → **System** und stelle **Shared Memory** auf **Project CARS 2**. Starte danach das Spiel neu: Es öffnet diesen Kanal nur beim Start, der Neustart gehört also zur Einstellung dazu.

Über diesen Kanal sieht der Mod deinem Rennen zu. Ohne ihn sieht er nie den Start der Session und nie, wie du über die Linie fährst, und das Rennen wird nicht gewertet: kein Ergebnis, kein Preisgeld, keine XP, keine Meisterschaftspunkte. Gefahren hast du es trotzdem. Es zählt nur nicht.

Gesagt wird es dir an drei Stellen, und alle drei sagen dasselbe:

- In der App, als bernsteinfarbenes Banner quer über den oberen Rand: **Shared Memory disabled in AMS2**, mit dem genauen Pfad darin. Die App weiß es erst, wenn sie mit einem laufenden AMS2 verbunden ist, das Banner erscheint also nach dem Verbinden, nicht vorher. **Dismiss** blendet es aus, solange die App geöffnet bleibt, und es kommt so lange wieder, bis die Einstellung steht.
- Im Spiel, bevor du auf Start drückst, färbt sich die Pille am oberen Rand bernsteinfarben: **SHARED MEMORY OFF** – *This race will NOT be scored: the mod cannot see it start or finish.* Diese schlägt jede andere Meldung, die diese Pille zeigen kann, denn sie ist die einzige, die das ganze Rennen sinnlos macht.
- In VR dieselbe Warnung in Bernstein auf dem Panel im Headset, mit dem Pfad darunter: *AMS2 > Options > System > Shared Memory = "Project CARS 2", then restart the game*.

Bleiben Rennen auch nach dieser Einstellung ungewertet, öffne **Settings** → **Support** → **View log**. Die Zeile, nach der du suchst, sagt, dass die Engine den Shared Memory von Automobilista 2 so und so viele Sekunden lang nicht lesen konnte, während dein Karriererennen lief, und dass dieses Rennen deshalb nicht gewertet werden kann. Sie endet mit der Bitte, das Protokoll einzuschicken, und genau das ist das Richtige damit: Die Einstellung steht bereits, und dieser Fehler wird noch verfolgt. [Einen Fehler melden](DE-Reporting-A-Bug) behandelt, wohin damit.

## Randlos, nicht Vollbild

AMS2 muss im randlosen Fenstermodus laufen. Nicht im Vollbild, nicht im einfachen Fenster.

Der Assistent beim ersten Start prüft das in **Step 3 of 5**, **Display requirement**: *The app covers the game window in management mode, so AMS2 must run in borderless.* Ist es bereits eingestellt, bekommst du ein grünes **Borderless is enabled.** und der Schritt ist erledigt. Ist es das nicht, bekommst du **AMS2 is not in borderless mode.** und zwei Knöpfe:

- **Fix it for me** schreibt die Einstellung, ohne dass du das Spiel öffnest, und kopiert vorher die Anzeigekonfigurationsdatei des Spiels (`graphicsconfigdx11.xml`, in deinem Automobilista-2-Dokumentenordner) als `.bak` daneben. AMS2 muss geschlossen sein: Bei laufendem Spiel ist der Knopf ausgegraut und eine bernsteinfarbene Zeile sagt **Close AMS2 first so I can edit the display config.**
- **Re-check** liest die Datei erneut, für den Fall, dass du die Einstellung lieber selbst in den Anzeigeoptionen des Spiels vornimmst.

**Continue** bleibt aus, bis dieser Schritt grün ist. Neben dem Finden deines Spiels ist er das Einzige im Assistenten, das du nicht überspringen kannst.

Und das ist der Grund. Im Verwaltungsmodus verdeckt die App das Spielfenster, und wenn du auf Race drückst, tritt sie zur Seite: Sie minimiert sich, holt AMS2 nach vorn und kommt nach dem Rennen von selbst zurück. Das ist **Auto-switch focus**, unter **Settings** → **App preferences**. Ein Fenster, das das Spiel exklusiv besitzt, lässt sich nicht verdecken, und der Fokus lässt sich ihm nicht sauber zurückgeben. Das übliche Symptom, wenn das schiefgeht, ist kein Absturz: Der Fokus springt zwischen den beiden Fenstern hin und her, und der Mauszeiger rutscht dir ein paar Sekunden nach der Rückkehr aus dem Spiel heraus.

Die Prüfung läuft einmal, im Assistenten. Stellst du AMS2 Monate später wieder auf Vollbild, sagt dir nichts in der App etwas davon – du merkst es am Mauszeiger.

Es gibt keinen Vollbildmodus und keine Möglichkeit, die Anforderung abzuschalten: Sowohl das Verdecken des Spielfensters als auch die Rückgabe des Fokus hängen daran.

Was die App nicht tut, ist während der Fahrt über dem Spiel zu liegen. Mit **Auto-switch focus** auf **Automatic**, so wie sie ausgeliefert wird, ist sie vom Start eines Rennens an minimiert, bis AMS2 wieder in seinem Menü ist. Auf **Manual** – und in VR mit eingeschaltetem **VR overlay panel** – überlässt sie dir die Fenster, mit den Bedienelementen oben rechts.

## Was der Mod mit deinem Custom Race macht

Jedes Rennen, das du startest, wird in das Custom Race von AMS2 geschrieben. Die App läuft dafür die Menüs des Spiels durch und füllt diesen Bildschirm aus.

Du siehst dabei zu. Zuerst **Hands off for a few seconds**: *We're about to walk through Automobilista 2's menus and write your race into Custom Race. The game can't tell our clicks from yours while that happens, so give us a few seconds.* Und die Regel, die dazugehört: *Don't touch the mouse, keyboard or wheel until you see ALL SET on screen. One click of yours lands in the same menu and undoes what we just wrote.*

Dann zeigt das Spiel **Setting up your race…** über einer Liste dessen, was gerade hineingeht: **RACE**, **RIVALS**, **AI DIFFICULTY**, **WEATHER**, **START TIME**, **START**, **PIT RULES** und **PRACTICE / QUALI**. Ein Feld, das du auf **Inherited** gestellt hast, steht ebenfalls in der Liste, mit **Your setup** als Wert, damit du siehst, dass es absichtlich unangetastet blieb. Wenn sich diese Abdeckung hebt, sagt dir die Pille, wie es gelaufen ist:

- **ALL SET** – *Your race is configured. Some of it will not show here until the race loads, so do not worry if something looks wrong: leave it and hit Start.* Nimm das wörtlich. Etliche Werte erscheinen erst auf dem Custom-Race-Bildschirm, wenn das Rennen lädt, und sie von Hand zu korrigieren ist genau der Weg, auf dem ein Rennen, das in Ordnung war, kaputtgeht.
- **CHECK THE SETUP** – *We could not apply everything. Check this before hitting Start:*, gefolgt von den Gruppen, die nicht angekommen sind. Sie sind genauso benannt wie auf der Abdeckung, plus zwei, die die Abdeckung nie auflistet, weil sie keine Einstellungen sind: **CAR** und **TRACK**. Steht eines von beiden in dieser Zeile, ist das Rennen nicht das, das dein Kalender behauptet.

**Auto race multipliers**, unter **Settings** → **Race setup**, hat eine Zeile für **Tyre wear** (Reifenverschleiß) und eine für **Fuel usage** (Spritverbrauch), jeweils auf **On** oder **Inherited**. Ein Aus gibt es nicht: **On** skaliert Verschleiß und Verbrauch bei kürzeren Rennen hoch, damit Strategie weiterhin zählt, die volle Distanz bleibt, wie sie ist, und **Inherited** schreibt gar nichts, sodass dein eigener Custom-Race-Wert gilt. Beide Zeilen enden gleich: *Either way your global setting is restored after each race.*

Eines noch für danach: Wenn du als Nächstes online gehst, schließe zuerst die App und starte das Spiel neu.

## Presets, und was Inherited wirklich erbt

Zwei Dinge können die Renneinstellungen anstelle des Mods bestimmen, und beide sehen so aus, als würde sich der Mod danebenbenehmen.

**Die Presets des Spiels selbst.** Ein Preset filtert die Streckenliste und schreibt eigene Regeln ins Custom Race – in denselben Bildschirm, in den wir schreiben. Im Spiel ist es leicht zu erkennen: Ist eines aktiv, ist die Liste der Austragungsorte auf dem Streckenbildschirm kurz, und unter dem Streckenfoto sitzen neben dem Knopf für die Kursauswahl zwei zusätzliche Knöpfe, einer für die Standardstrecken des Presets und einer, der den Preset-Filter abschaltet. Schalte diesen Filter ab, bevor du aus der App ein Rennen startest. Wenn ein Rennen mit einer Regel oder einer Strecke hochkommt, die du nicht gewählt hast, sieh zuerst hier nach.

**Geerbte Felder.** Unter **Settings** → **Race setup** entscheidet der Block **Auto or Inherited** Feld für Feld, wer zuständig ist: *Per field: Auto = the career sets it for you; Inherited = we leave it alone and your own Custom Race setup applies.* Die Felder sind **Start time**, **Time progression**, **Start type**, **Pit rules**, **AI difficulty** und **Practice & qualifying**. Der Hinweis unter dem Block ist der Teil, den man überliest: *Applies to calendar races. The calibration race, contract trials and special events always use their own setup. Inherited means the game keeps whatever that field was last set to in Custom Race.* Dieser letzte Satz schließt ein, was ein Preset dort hinterlassen hat, als du es zuletzt benutzt hast. Bring ein Preset und ein paar geerbte Felder zusammen, und deine Rennen kommen mit fremden Regeln heraus.

Ein Feld hat seine eigene Ausnahme. **AI difficulty** auf **Inherited** gibt die KI-Stärke überall dem Spiel zurück, nur bei einem Rennen nicht: *Gate qualifiers still force maximum AI* – das ist der Lauf mit dem Abzeichen **SUPERLICENSE TEST**, der auf Maximum läuft, ganz gleich, was du eingestellt hast.

Das Wetter steht nicht in diesem Block. Es hat sein eigenes Bedienelement im Abschnitt **Weather** desselben Bildschirms: **Weather source**, wobei **Inherited** stehen lässt, was du im Custom Race eingestellt hast, **Random** das Spiel würfeln lässt und **Your picks** einen Verlauf aus dem Wetter baut, das du angehakt hast.

## Das Safety Car

**Settings** → **Race setup**, im Block **Auto race multipliers**: **Safety car / Full Course Yellow**, mit **On**, **Off** und **Inherited**. Voreingestellt ist **On**.

**On** erzwingt die Regel für jedes Rennen, das die App startet: Nach einem Zwischenfall auf der Strecke kann eine Full Course Yellow ausgerufen werden. Scharf ist nicht dasselbe wie garantiert – das Spiel entscheidet weiterhin, ob ein Zwischenfall eine verdient, ein sauberer Nachmittag sieht also schlicht keine. **Off** erzwingt sie überall aus. **Inherited** schreibt die Regel gar nicht, es läuft also, was in deinem eigenen Custom Race steht, und ein Preset zählt hier als dein eigenes.

Wenn du das Safety Car also in jedem Rennen verfügbar haben willst, ist **On** die ganze Antwort, und du musst im Spiel selbst nichts anfassen. Wenn du nie eines siehst, lies zuerst diese Zeile: Auf **Inherited** fragt der Mod gar nicht danach.

## VR-Starts lesen eine andere Anzeigekonfiguration

Randlos ist eine Einstellung für den flachen Bildschirm. Der Assistent liest und schreibt die Anzeigekonfiguration, die das Spiel für sein Desktop-Fenster benutzt, und das ist die einzige, die er anfasst. Startest du über **SteamVR**, über **Oculus VR** oder per **Choose in Steam** in den OpenXR-Modus von AMS2, baut das Spiel sein Fenster aus seinen eigenen VR-Anzeigeeinstellungen, die die App weder liest noch repariert. Ein grüner Haken im Assistenten ist kein Versprechen über dieses Fenster.

Wichtig ist das, weil ein Rennen so aufgebaut wird: Der Mod steuert die Spielmenüs im Desktop-Fenster. Ist dieses Fenster minimiert, hinter etwas anderem versteckt oder wird es gar nicht erst gezeichnet, kommen die Schreibvorgänge nur halb an – und das erreicht dich als **CHECK THE SETUP** mit einer Liste von Gruppen oder als Rennen mit falschem Auto oder falscher Strecke. Halte den Desktop-Spiegel von AMS2 auf dem Bildschirm, während der Aufbau läuft, und warte auf **ALL SET**, bevor du irgendetwas anfasst.

Shared Memory ist in VR genau dieselbe Anforderung, und die Warnung dazu erscheint auf dem Panel im Headset.

## Wenn der Mod im Spiel überhaupt nicht zeichnen kann

Wenn die Abdeckung und die Pille nie erscheinen – kein **Setting up your race…**, kein **ALL SET** –, hängt etwas anderes im Renderer des Spiels und das Ingame-Overlay wird nie gezeichnet.

Der bekannte Fall ist NVIDIAs Smooth Motion: In der NVIDIA App unter **Graphics** → **Automobilista 2** → **Smooth Motion** abschalten und danach das Spiel neu starten. Aufnahme- und Streaming-Overlays, die sich in DirectX einhaken, können dasselbe anrichten.

Du musst nicht raten, welches Programm es ist. **Settings** → **Support** → **View log** benennt es.

## Wofür AMS2 neu gestartet werden muss

- Shared Memory einschalten.
- Die Reparatur des randlosen Modus, die bei geschlossenem Spiel geschrieben wird.
- Smooth Motion abschalten.
- Eine Änderung an **Most cars on track**, unter **Settings** → **Performance**: *New limit saved. AMS2 reads it when it starts — if the game is open right now, restart it to race with this limit.*
- Das Banner **The grids on track are out of date**: Fahrer haben bei laufendem Spiel die Cockpits gewechselt, und AMS2 liest die Startfelder nur beim Start. Das Banner trägt einen Knopf **Restart AMS2 now**, der das für dich erledigt.

## Wenn etwas seltsam aussieht

- **„Ich bin das Rennen zu Ende gefahren und es hat nie gezählt"** – Shared Memory. Bevor du auf Start gedrückt hast, hätte die Pille im Spiel **SHARED MEMORY OFF** angezeigt. Stelle es in AMS2 ein und starte das Spiel neu.
- **„Auf der Pille steht CHECK THE SETUP"** – lies die unterste Zeile der Pille: Sie benennt die Gruppen, die nicht angekommen sind. Ein im Custom Race aktives Preset und, in VR, ein Desktop-Fenster, das nicht auf dem Bildschirm liegt, sind die zwei üblichen Gründe.
- **„Die Maus rutscht nach ein paar Sekunden immer wieder aus dem Spielfenster"** – AMS2 läuft nicht randlos.
- **„Der Assistent lässt mich nicht weiter"** – **Display requirement** ist nicht grün. Schließe AMS2 und drücke **Fix it for me**; der Schritt wird auf der Stelle grün. **Re-check** ist für den Fall gedacht, dass du es stattdessen selbst im Spiel eingestellt hast.
- **„Das Rennen startete mit einer Strecke oder einer Regel, die ich nicht gewählt habe"** – ein im Spiel eingeschalteter Preset-Filter, oder dieses Feld steht in **Settings** → **Race setup** auf **Inherited**.
- **„Ich bekomme nie ein Safety Car"** – prüfe **Safety car / Full Course Yellow**. Auf **Inherited** entscheidet der Wert des Spiels; **On** macht es für jedes Rennen scharf, wobei das Spiel weiterhin beurteilen muss, ob ein Zwischenfall eines wert ist.
- **„Im Spiel taucht nichts auf: keine Abdeckung, keine Pille"** – etwas umklammert den Renderer. **Settings** → **Support** → **View log** benennt es.
- **„Ich habe randlos eingestellt, aber in VR startet das Spiel trotzdem im Vollbild"** – VR-Starts lesen ihre eigenen Anzeigeeinstellungen, die der Assistent nicht anfasst.
- **„Randlos kostet mich Bilder pro Sekunde gegenüber Vollbild"** – randlos ist Pflicht, und einen Vollbildmodus gibt es nicht. Auf **Automatic** ist die App das ganze Rennen über minimiert, sie zeichnet während der Fahrt also nicht über das Spiel. Der Hebel, den du hast, ist **Settings** → **Performance** → **Most cars on track**.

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

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
