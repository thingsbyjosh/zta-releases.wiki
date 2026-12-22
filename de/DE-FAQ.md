# Häufige Fragen

Kurze Antworten auf das, was am häufigsten gefragt wird, jeweils mit einem Verweis auf die Seite, die es ausführlich behandelt.

## Rating und REP sind zwei Zahlen

Unter deinem Namen, oben rechts auf jedem Bildschirm, schreibt die App **RATING** und eine vierstellige Zahl. Das ist dein sportliches Niveau, an dem dich ein Team misst.

Deine Reputationspunkte sind eine andere Zahl. Sie beginnen bei 0, bleiben lange zwei- oder dreistellig und erscheinen in den **Ergebnissen** als **REP**-Karte neben der **ELO**-Karte, jede mit eigenem Vorher, Nachher und Änderung.

Zu wissen, welche welche ist, entscheidet, wie du eine Anforderung liest. Eine vierstellige Anforderung verlangt Rating. Ein Cockpit, gesperrt mit **Requires Title reputation (REP 400)**, verlangt Reputationspunkte.

Keine der beiden Zahlen öffnet Kategorien. Das tut dein Karrierelevel, XP hebt es, und jedes Level verlangt auch eine Rennlizenz. [Glossar](DE-Glossary) trennt sie und sagt, was jede bewegt.

## Was braucht Version 0.8.3?

Automobilista 2 **1.7.0** (Builds 1.7.0.24 und 1.7.0.25). Auf älteren Builds antwortet die App **AMS2-Version nicht unterstützt**. Bleibst du auf dem Steam-Zweig `previousbuild`, behalt Zero to Apex 0.8.2. Sichere `%LocalAppData%\ZeroToApex\saves` vor der Installation, öffne eine aktualisierte Karriere nicht wieder mit 0.8.2 und geh danach zu **Einstellungen** → **Spiel-Assets** → **Neu generieren**. [Versionen und Updates](DE-Versions-And-Updates)

## Rennlizenzen

Ab 0.8.3 verdienst du Lizenzen durch Fahren, von der National-Lizenz bis zu den Superlizenzen, und KI-Fahrer brauchen sie auch. **Profil** → **Rennlizenzen** zeigt, was du hast, was als Nächstes kommt und was bald verfällt. Ein Team, das dich nicht verpflichten kann, sagt, welche Lizenz fehlt. Karrieren, die du schon hast, bekommen die Lizenzen, die ihre Ergebnisse verdient haben. Formel-Meisterschaften aus der Zeit vor 2015 brauchen keine: Kauf das Auto und bezahl das Rennen. Die Anforderungen stehen in [Glossar](DE-Glossary).

## Patreon-Stufen

Unterstützer auf höheren Stufen werden ab 0.8.3 erkannt. Melde dich in der App von Patreon ab (**Trennen**) und wieder an, um deine Stufe aufzufrischen.

## Vor der Installation

Du brauchst Windows 10 oder 11 in 64 Bit und Automobilista 2, über Steam gekauft und mindestens einmal gestartet, damit das Spiel seinen Benutzerordner angelegt hat. Linux, Proton und das Steam Deck werden nicht unterstützt und nicht getestet. [Voraussetzungen und Kompatibilität](DE-Requirements-And-Compatibility) erklärt, warum diese Antwort härter ausfällt als „ist doch nur eine Windows-App".

Du brauchst nicht jedes DLC. Im **Baum** tragen die Kategorien, die kostenpflichtige Inhalte brauchen, ein lila **DLC**-Tag; der Rest läuft mit Inhalten, die du mit dem Spiel schon bekommen hast. Eine fehlende Strecke streicht keinen Lauf, sondern verlegt ihn, und die Karte unter **Rennen** sagt das mit **⇄ swapped**; eine Kategorie ohne nutzbares Auto sperrt sich dagegen mit **Erfordert DLC** und dem Namen des Pakets. [DLC und fehlende Inhalte](DE-DLC-And-Missing-Content)

Triple-Screen-Systeme werden unterstützt. Was ein Triple-Screen-System aufhält, ist fast immer der Anzeigemodus dahinter, denn solche Systeme stehen meist auf Vollbild, und der Schritt **Anzeigeanforderung** im Einrichtungsassistenten wird erst grün, wenn er das randlose Fenster liest. **Für mich beheben** setzt das bei geschlossenem Spiel.

Virenscanner reagieren manchmal auf die App, weil ein Karrieremodus bedeutet, dass sich während des Spiels eine Schicht ans Spiel hängt. Der Download ist signiert, und jedes Release veröffentlicht eine Liste von SHA-256-Hashes, du kannst deine Datei also vor dem Starten prüfen. Entscheidest du dich für eine Ausnahme, decken drei Ordner ab, was die App anfasst: der Installationsordner, `%LOCALAPPDATA%\ZeroToApex` und dein Automobilista-2-Spielordner. [Installation](DE-Installing) hat die volle Reihenfolge, Quarantäne zuerst. Antivirus hat einen eigenen Bildschirm, **AMS2-Bridge konnte nicht gestartet werden**, er ist also nie die Ursache eines Start-Timeouts.

Alles, was die Karriere tut, ist Einzelspieler. Dein Rennen wird in das eigene Custom Race von Automobilista 2 geschrieben und das Ergebnis von dort zurückgelesen, nichts davon berührt also Online-Lobbys, und es sind weder Koop noch eine geteilte Karriere geplant. [Bekannte Grenzen](DE-Known-Limitations)

## Die App muss das Spiel starten

Drück **Spielen**. Die App legt ihre Brückendatei in deinen Automobilista-2-Ordner, startet das Spiel über Steam und bleibt mit ihm im Gespräch. Startest du AMS2 selbst, aus Steam oder über eine Verknüpfung, bekommst du schlichtes, unmodifiziertes AMS2: Windows liest diese Datei nur beim Start des Spiels, ein bereits laufendes Spiel lässt sich also nachträglich nicht anbinden. Es gibt keine Einstellung, die das ändert, und der Knopf bietet stattdessen **AMS2 neu starten** an. [Die Verbindung mit AMS2](DE-Linking-With-AMS2)

Zwei Einstellungen im Spiel müssen stimmen. **Shared Memory** muss in den Systemoptionen des Spiels auf **Project CARS 2** stehen, danach ein Neustart – ohne das sieht der Mod dein Rennen weder starten noch enden, es wird also nichts gewertet. Und AMS2 muss im randlosen Fenster laufen, denn die App legt sich über das Spielfenster, während du deine Karriere verwaltest, und gibt den Bildschirm frei, wenn du fährst. Der Einrichtungsassistent prüft beides. [Erforderliche AMS2-Einstellungen](DE-Required-AMS2-Settings)

**AMS2 ist nicht rechtzeitig gestartet.** ist nicht das Ende des Versuchs. Die App wartet rund zwei Minuten, und die üblichen Ursachen liegen bei Steam: ein Update, ein Shader-Aufbau nach einem Spiel-Patch, eine kalte Festplatte oder das Startfenster von Steam, das offen steht und auf eine Antwort wartet, die niemand gegeben hat. Lass die App offen – sie verbindet sich selbst, sobald das Spiel endlich antwortet.

**Verbinde…** über eine Weile heißt für sich genommen nichts, denn AMS2 braucht weit mehr als ein paar Sekunden bis zu seinem Hauptmenü, im VR noch länger. Nimm es erst als echtes Problem, wenn das Spiel schon eine Weile in seinem Hauptmenü steht. Die eine Ursache, die man kennen sollte: Nur eine Kopie des Spiels kann die Verbindung halten – bei zwei offenen AMS2 verbindet sich keine. [Fehlersuche](DE-Troubleshooting)

## Das Rennen aufbauen

Während der Mod dein Rennen schreibt, lass Maus, Tastatur und Lenkrad in Ruhe, bis sich die Abdeckung hebt. Ein Klick von dir landet im selben Menü und macht es zunichte. Und dann lies die Plakette, statt sie nur zu streifen.

| Plakette | Was zu tun ist |
|---|---|
| **ALL SET** | Starten. Mehrere Werte erscheinen erst auf dem Custom-Race-Bildschirm, wenn das Rennen lädt – also nichts „korrigieren". |
| **CHECK THE SETUP** | Ein Teil ist nicht angekommen, und die Zeile darunter nennt die Gruppen. Stehen dort **CAR** oder **TRACK**, ist das Rennen nicht das, was dein Kalender sagt. Zurückgehen und neu starten. |
| **SHARED MEMORY OFF** | Dieses Rennen wird überhaupt nicht gewertet. Stell die Einstellung in AMS2 richtig und starte das Spiel neu, bevor du fährst. |

Drei Dinge sorgen dafür, dass ein Aufbau nur halb ankommt: ein im Spiel aktives Preset, das die Streckenliste filtert und seine eigenen Regeln in denselben Bildschirm schreibt, in den der Mod schreibt; ein Auto oder eine Strecke, die du zwischen zwei Starts von Hand in den Menüs des Spiels geändert hast; und, im VR, ein Desktop-Fenster, das minimiert oder verdeckt ist, während der Mod es steuert. An einem Multiclass-Wochenende ist es zu erwarten, dass **Rivalen** anders zurückgelesen wird – das Spiel übernimmt dort, wie die Autos auf die Klassen verteilt werden.

Die Zahl, die darüber entscheidet, wie lange du unterwegs bist, ist die große unter **Rennlänge** und nicht die Überschrift des Laufs: Ein Sechs-Stunden-Lauf bei 25 % ist immer noch anderthalb Stunden. Ein Kalenderrennen zu kürzen kostet dich nichts, denn der Preis ist der Preis des Laufs, egal welche Distanz du fährst. Sonderveranstaltungen sind die Ausnahme und sagen das unter den Knöpfen. Ist die Auswahl ausgegraut, achte auf die goldene Sperrmarkierung in der Kopfzeile: **ASSESSMENT: ALL FIXED**, **TRYOUT: TEAM CAR** und ein angenommener Ersatzeinsatz legen die Länge fest, **SET BY CONTRACT** und **Meisterschafts-Lackierung** nicht. [Wetter und Rennformat](DE-Weather-And-Race-Format) · [Der Vorstartbildschirm](DE-Pre-Race)

## Ergebnisse, die nicht ankommen, und Ergebnisse, die falsch aussehen

Die Linie zu überqueren und das Rennen zu verlassen sind zwei Schritte, und die App wartet auf den zweiten. Lies den Titel auf dem Wartebildschirm: **Rennen gestartet** heißt, das Rennen ist noch nicht gewertet; **Rennen gewertet** heißt, dein Ergebnis existiert und wartet darauf, dass du die Sitzung verlässt und ins Hauptmenü des Spiels zurückkehrst.

Ein Rennen, das gar nicht gezählt hat, liegt fast immer an **Shared Memory**. Vor dem Start hätte die Plakette im Spiel **SHARED MEMORY OFF** gezeigt. Die andere Ursache ist ein Rennen, das nicht das ist, was die App aufgebaut hat – änderst du Strecke oder Klasse in den Menüs des Spiels, nachdem der Mod dein Rennen geschrieben hat, wird das Ergebnis verworfen. Das gilt auch für das Kalibrierungsrennen, weshalb es immer wieder verlangt werden kann, obwohl du es gefahren bist.

In die Garage zurückzukehren ist eine Aufgabe, du bekommst also **DNF** statt der Position, auf der du unterwegs warst. Bist du früh fertig, nimm das spieleigene **Simulate to end**, bevor du die Sitzung verlässt. Strafen werden überhaupt nicht gelesen: Der Mod beobachtet Kontakte, gestrichene Runden, schwarze Flaggen und Schäden – eine Strafe fürs Rasen in der Boxengasse erreicht dich also nur über die Position, auf der du ins Ziel kommst, und eine Zeitstrafe, die das Spiel nach der Zielflagge verhängt, kommt zu spät, um gesehen zu werden. [Dein Ergebnis lesen](DE-Reading-Your-Results) · [Bekannte Grenzen](DE-Known-Limitations)

**P0** und null Punkte in einer Meisterschaft, der du beigetreten bist, ist keine gelöschte Saison. **MY CHAMPIONSHIPS** zeigt deinen Platz in der Serientabelle, und in dieser Tabelle stehst du erst, wenn ein Lauf der Serie abgerechnet ist. In **Zeiten** heißt ein Strich unter **GAP** „hier kein verlässlicher Abstand" und nie „überrundet", und das Protokoll behält deine letzten 80 Rennen. [Championships](DE-Championships) · [Rennzeiten](DE-Times)

## Geld

Du startest mit 20.000 Credits. Pleite zu sein beendet keine Karriere: Der Kontostand kann nicht unter null fallen, der Startknopf wird zu **Need · Cr N** und tut dann schlicht nichts, und die Versicherungsprämie der Saison wird übersprungen statt berechnet und später nachgeholt, wenn du sie decken kannst.

Autos, die du besitzt, kannst du in der **Garage** verkaufen. Ein Auto bringt einen Anteil seines Preises, der mit der gefahrenen Distanz sinkt, und zahlt danach, was du dafür bezahlt hast. Nicht verkaufen kannst du ein Auto, das für ein noch nicht abgerechnetes Rennen gemeldet ist, das einzige Auto für einen aktiven Vertrag oder ein Geschenk. Vor 0.8.3 gekaufte Autos werden weiter auf die alte Art verkauft.

Der Sponsoren-Shop ist kein Reiter. Er ist ein Schritt nach den **Ergebnissen** und öffnet nur, wenn du in deiner Klasse unter den ersten drei ins Ziel kommst. Einer, den du verlassen hast, wartet auf dich: **Sponsoren** trägt **Shop ausstehend von deinem letzten Rennen — Öffnen**, bis du ihn nutzt. [Der Sponsorenshop](DE-Card-Shop) · [Sponsorenkarten](DE-Sponsor-Cards)

Zwei Rechnungen werden verwechselt. Der **Deductible** in den **Ergebnissen** ist dein Selbstbehalt für die Reparaturen dieses Wochenendes, und er wächst damit, wie hart das Auto getroffen wurde. Die **Insurance premium** bei **Season end** ist die jährliche, für deine Verträge beim Jahreswechsel berechnet.

Eine Serie, die sich anfühlt, als zahle sie nichts, hat meist ein Auto-Problem statt ein Börsenproblem. Die historischen Kategorien und die Spitzenprototypen laufen absichtlich mit dünnen Börsen: Mieten kann dort mehr kosten, als ein Sieg zahlt, und dieselbe Serie wird in einem eigenen Auto profitabel. Dieselbe Rechnung lohnt sich vor einem Sonderevent. [Geld](DE-Money) · [Special Events](DE-Special-Events)

## Verträge, Angebote und Kalender

Es gibt keinen Markt-Reiter und keinen Verhandlungstisch. Alles rund um Cockpits liegt im **Paddock**, in vier Reitern: **Angebote** (was ein Team vorschlägt, du unterschreibst oder lehnst ab), **Fahrer gesucht** (freie Cockpits, um die du dich gegen andere Kandidaten bewirbst), **Meine Verträge** und **Das Paddock**.

Bewerben setzt dich auf eine engere Liste, und das Team entscheidet nach zwei deiner Rennen oder drei Wochen, je nachdem, was zuerst kommt. Verlangt es eine Probefahrt, gibt dir ein Sieg das Cockpit. Eine Ablehnung nennt den Grund, auch eine fehlende Lizenz.

Jede Meisterschaft öffnet ihr eigenes Transferfenster, wenn noch drei Läufe übrig sind, und schließt es zwei Wochen nach ihrem letzten Lauf. Deine erste Saison beginnt mit Angeboten nach dem Kalibrierungsrennen.

Die Uhr bewegt sich nur, wenn du sie bewegst, und läuft nie rückwärts. Dich für einen Lauf in mehreren Wochen anzumelden bewegt die Zeit Tag für Tag vor, nach einer Bestätigung, die dir sagt, welche Läufe du verlierst und welche Angebote unterwegs ablaufen. **Zeit vorspulen** hat auch **+1 Tag** und **+1 Woche**.

Einen Lauf einer Vertragsserie auszulassen zählt als Nichtantritt, bis zu drei: Die Warnung zeigt, wie viele du hast, und an der Grenze beendet das Team den Vertrag, berechnet die Ausstiegsklausel und nimmt dir Reputation. Mitten in der Saison einzusteigen schließt die früheren Läufe, ohne sie zu zählen. Zwei Läufe am selben Tag kollidieren. Unter Vertrag gehören Auto und Lackierung dem Team, auf dem Vorrennen-Bildschirm mit **SET BY CONTRACT** markiert. [Verträge](DE-Contracts) · [Der Fahrermarkt](DE-The-Driver-Market) · [Die Uhr und der Kalender](DE-The-Clock-And-The-Calendar)

## Die KI und das Feld um dich herum

Das **Karrieretempo**, die Wahl Leicht / Normal / Schwer beim Erstellen der Karriere, skaliert Geld, REP und XP, die du verdienst, um ein Viertel in beide Richtungen. Die KI rührt es nicht an. Du kannst es später in den **Einstellungen** ändern, und es gilt ab deinem nächsten Ergebnis.

Das KI-Niveau ist ein eigener Block in **Einstellungen**, auf der spieleigenen Skala von 70 bis 120. **Mittel** geht nie unter 80, weil 80 die Untergrenze seines Bandes ist; **Easy** ist die Voreinstellung, die darunter läuft, und **Adaptive** und **Fixed** reichen beide bis 70. Bei einer Voreinstellung stammt die Zahl aus dem Niveau der Serie, in die du einsteigst, eine Serie auf niedrigem Niveau bleibt also mild, wie hoch das Band auch reicht – **Fixed** ist der Modus, der überall genau die Zahl fährt, die du einträgst. Nichts am Jahreswechsel hebt irgendetwas davon an.

Bei **Adaptive** ist die große Zahl auf der Karte dein Niveau – der Durchschnitt über deine Kategorien plus dein **Manual trim** –, während ein Rennen mit der eigenen Zahl dieser Kategorie läuft, weshalb App und Spiel sich widersprechen können. Fahr über die Zahl und lies **NACH KATEGORIE**.

Aggression auf **Niedrig** entschärft das Feld nicht. Sie senkt, wie hart alle angreifen und verteidigen; der als aggressiv angelegte Rivale ist immer noch das aggressivste Auto da draußen, und oberhalb von **Mittel** ebnet das Spiel jeden Fahrer auf denselben Wert ein. Ein Rennen ignoriert die Einstellung völlig: Ein **SUPERLIZENZ-TEST** läuft immer auf Maximum. [Schwierigkeit und adaptive KI](DE-Difficulty-And-Adaptive-AI)

Ändern sich die Fahreraufstellungen, lädt die App sie im laufenden Spiel neu, auch nachdem du ein Rennen vorzeitig verlassen hast. Sie bittet nur um einen Neustart, wenn das scheitert, mit **Die Aufstellungen auf der Strecke sind veraltet** und einem Knopf **AMS2 jetzt neu starten**. Erkennst du die Namen gar nicht, wurde das Feld verworfen statt veraltet gelassen, und ein Lackierungspaket, das die Lackierungen umbenannt hat, auf die das Feld zeigt, ist der übliche Grund. Deine eigenen KI-Dateien werden nie zerstört: Beim ersten Anfassen einer Klasse legt der Mod deine Datei beiseite und behält sie, und **Originale wiederherstellen** gibt alle zurück. Diese Wiederherstellung hält bis zum nächsten Start, weil **Spielen** die Aufstellungen neu schreibt. [Gegner und Startfelder](DE-Rivals-And-Grids)

## Inhalte, Skins und Veranstaltungen

Ein Auto, das beim ersten Verbinden aus der **Garage** verschwindet, wurde nicht gelöscht. Bevor AMS2 einmal neben der App gelaufen ist, wird nichts gefiltert; beim ersten Auslesen deiner Installation fällt heraus, was du nicht nutzen kannst. **Einstellungen** → **Inhalte & DLC** → **Verwalten** nennt das Paket und welcher der drei Gründe zutrifft – **Nicht erkannt**, **Nicht in deinem Steam-Konto** oder eine Zeile, die du selbst auf **Aus** gestellt hast. [Garage](DE-Garage) · [DLC und fehlende Inhalte](DE-DLC-And-Missing-Content)

Ein Skin-Paket, das kein **INSTALLIERT** anzeigt, wird nach den Lackierungen beurteilt, die es in deinem Spiel findet, nicht nach der abgelegten Datei. Starte zuerst AMS2 neu, denn das Spiel liest Lackierungen nur beim Start. Ein installiertes 7-Zip zählt nur fürs Entpacken des Archivs, und die App sagt ausdrücklich, wenn es fehlt. [Skins](DE-Skins) · [Lackierungen und Skin-Packs](DE-Skins-And-Liveries)

Sonderveranstaltungen laufen nach der echten Uhr und nicht nach deinem Karrieredatum, die Uhr vorzustellen öffnet oder schließt also keine. Anklickbar ist nur eine Karte mit **LIVE**; **NEEDS {PRODUCT}** heißt, dass die Veranstaltung auf Inhalten läuft, die du nicht besitzt, und sie öffnet sich von selbst, sobald du sie hast; ein schraffierter Schleier **SUPPORTER-INHALT** schickt dich zu Patreon statt ins Rennen. Die Credits sind die einzige vorab angekündigte Belohnung – der REP-Anteil taucht in **Ergebnisse** auf, und die XP sind mit Absicht klein, denn eine Veranstaltung wird wie ein Einstiegsrennen gewertet. [Special Events](DE-Special-Events)

## Im Headset

Zwei Schalter werden verwechselt. **Spielstart-Modus** ist das, was das Spiel im VR startet – **Flat** oder **VR**, daneben die Runtime-Wahl als **SteamVR**, **Oculus VR** oder **In Steam wählen**. **VR-Overlay-Panel** ist etwas anderes: das schwebende Panel, das die App im Headset zeigt. Das Panel auszuschalten hindert dich nicht daran, im VR zu spielen, und es einzuschalten ist nicht das, was VR zum Laufen bringt.

Das Panel startet, wenn du **Spielen** drückst, nicht wenn du die App öffnest – die Reihenfolge, die funktioniert, ist also: **Spielen** drücken, dann das Headset aufsetzen, während das Spiel lädt. Es klappt in den Menüs aus und zieht sich während der Fahrt zurück, und auf der Strecke holt es nichts zurück. **In Steam wählen** ist der Weg, den die Kompensation für Motion-Rigs braucht, und dieser Weg aktiviert nichts im Headset, weil die App nicht wissen kann, welche Option du im Startfenster von Steam angeklickt hast. [Im VR spielen](DE-Playing-In-VR) · [Ohne Maus navigieren](DE-Navigating-Without-A-Mouse) · [Fehlersuche im VR](DE-VR-Troubleshooting)

## Dein Spielstand, Updates und Hilfe

Deine Karriere liegt in `%LOCALAPPDATA%\ZeroToApex`, nicht in deinem AMS2-Spielstand, und Updates rühren sie nie an. Du kannst drei Karrieren gleichzeitig halten, eine je Steckplatz, jede mit eigenem Geld, eigenen Verträgen und eigener Schwierigkeit je Kategorie. Sicher eine, indem du das Spiel schließt und ihren Ordner aus dem Spielstandordner herauskopierst. [Wo dein Speicherstand liegt](DE-Where-Your-Save-Lives)

Die App sucht bei jedem Öffnen nach einer neuen Version. **Später** blendet dieses Fenster nur bis zum nächsten Öffnen der App aus und lehnt nicht dauerhaft ab, und **Jetzt installieren** lädt herunter, installiert und startet die App für dich neu. Starte danach auch AMS2 neu, damit das Spiel die Startfelder neu einliest. [Versionen und Updates](DE-Versions-And-Updates)

Eine Deinstallation lässt deine Karrieren in Ruhe, es sei denn, du setzt auf der Bestätigungsseite des Deinstallationsprogramms den Haken bei **Delete the application data**. Sie stellt deine ursprünglichen KI-Dateien zurück und entfernt die Datei, über die sie sich einklinkt; was sie bewusst nicht anfasst, ist der Lackierungsordner des Spiels, denn diese Lackierungen sind Spielinhalte, und dort liegen auch die Pakete anderer Leute. [Aktualisieren und deinstallieren](DE-Updating-And-Uninstalling)

Die App gibt es in dreizehn Sprachen: Englisch, Spanisch, Deutsch, Französisch, Italienisch, Portugiesisch (Portugal und Brasilien), Russisch, Koreanisch, vereinfachtes Chinesisch, Türkisch, Polnisch und Ungarisch. Wähle deine über die Flagge in der oberen Leiste. [Bei deiner Sprache helfen](DE-Helping-With-Your-Language) erklärt, wie du eine Übersetzung korrigierst oder eine weitere ergänzt.

Wenn du etwas meldest, sind die anzuhängenden Dateien die hinter **Einstellungen** → **Support** → **Log ansehen**, und die zu nennende Version steht unter **Einstellungen** → **Updates** als **Current version:**. Jeder Startversuch, jede Abbuchung, jede Änderung der Schwierigkeit und jede abgerissene Verbindung wird in diesen Ordner geschrieben. [Einen Fehler melden](DE-Reporting-A-Bug)

## Wenn etwas nicht stimmt

- **„Ich gewinne jedes Rennen, ohne zu fahren, und die Ergebnisse sehen falsch aus"** – **Rennsimulation (Debug)** ist an. Achte auf die gelbe Markierung **SIM** in der oberen Leiste; der Schalter steht in **Einstellungen** → **App-Einstellungen**, mit einer Kopie auf dem **Spielen**-Bildschirm.
- **„Meine Reiter sind verschwunden"** – sie blenden sich aus, während ein Rennen gestartet ist. **Zurück** bringt dich zurück zum **Zentrale** (der Startseite), und sie kommen wieder, sobald das Ergebnis da ist.
- **„Ich hänge auf dem Hände-weg-Bildschirm fest"** – er blockiert nie: Er zählt herunter und startet das Rennen selbst, und **Fortfahren** überspringt ihn. Was hängt, liegt dahinter, im Spiel.
- **„Ich habe ein DNF für ein Rennen bekommen, in das ich nie eingestiegen bin"** - du warst dafür angemeldet. Ein Vertrag meldet dich für die Saison an, für die du unterschreibst.
- **„Zwei Rennen liegen Tage auseinander und die App nennt es eine Kollision"** – ein Lauf belegt sein Wochenende, nicht nur seinen Tag, und je größer die Kategorie, desto mehr vom Wochenende nimmt er.
- **„Ich kann meine Lackierung nicht mehr wählen"** – ein Vertrag legt Auto und Lackierung fest. Die Kopfzeile vor dem Rennen sagt **SET BY CONTRACT**.
- **„Die Wertung zählt mich doppelt"** - die Tabellen sind unter dem Namen abgelegt, den das Spiel meldet, nicht unter dem auf deiner Fahrerkarte. Nach einer Umbenennung führt der Mod deine Zeilen zusammen; siehe [Bekannte Grenzen](DE-Known-Limitations).
- **„Ich habe die Superlizenz, und die Läufe sind immer noch gesperrt"** - diese Meisterschaft ist auch ein geschlossenes Feld. Die Lizenz öffnet es; das Cockpit kommt weiterhin aus einem Vertrag. [Superlizenzen](DE-Superlicenses)
- **„Ein Kalenderlauf verweigert den Klick"** – achte auf **Auf Einladung**, **Erfordert Superlizenz**, **Erfordert DLC** oder **Ein Rennen pro Tag** auf der Karte.
- **„P4 steht unter P3"** – korrekt. Prototypenklassen zählen abwärts, P4 ist also die Einstiegsklasse. Lies das Niveau an der Spalte im **Baum** ab.
- **„Jedes Auto in der App sieht gleich aus"** – die Autofotos werden aus deiner eigenen Kopie des Spiels gebaut und du hast diesen Schritt übersprungen. **Einstellungen** → **Spiel-Assets** → **Neu generieren**.
- **„In jedem Rennen fährt ein Safety Car"** – **Safety-Car / Full Course Yellow** steht standardmäßig auf **An** und erzwingt die Regel im ganzen Kalender. **Aus** nimmt sie heraus.
- **„Meine Reifen verschleißen nie"** - **Reifenverschleiß** auf **Übernommen** heißt, dass deine eigene Einstellung in Automobilista 2 läuft. Steht er auf **An**, skaliert der Mod den Verschleiß für kürzere Rennen.
- **„Im Spiel taucht nichts auf: keine Abdeckung, keine Plakette"** – etwas legt sich um den Renderer des Spiels, bekannt ist NVIDIA Smooth Motion. Das Support-Protokoll nennt es.
- **„Die App verdeckt mein Spielfenster"** – das ist der Verwaltungsmodus, und deshalb muss AMS2 im randlosen Fenster laufen. Sie tritt von selbst zur Seite, wenn ein Rennen startet.
- **„Die App schließt sich ohne Fehlerfenster"** – lass den aktuellen Build einmal laufen, lass ihn sich schließen, und schick das Panic-Protokoll aus dem Protokollordner mit deiner Meldung.

## Siehe auch

- [Glossar](DE-Glossary)
- [Fehlersuche](DE-Troubleshooting)
- [Bekannte Grenzen](DE-Known-Limitations)
- [Dein erstes Rennen, von Anfang bis Ende](DE-Your-First-Race-Start-To-Finish)
- [Erforderliche AMS2-Einstellungen](DE-Required-AMS2-Settings)
- [Die Verbindung mit AMS2](DE-Linking-With-AMS2)
- [Dein Ergebnis lesen](DE-Reading-Your-Results)
- [Geld](DE-Money)
- [Verträge](DE-Contracts)
- [Schwierigkeit und adaptive KI](DE-Difficulty-And-Adaptive-AI)
- [Wo dein Speicherstand liegt](DE-Where-Your-Save-Lives)
- [Einen Fehler melden](DE-Reporting-A-Bug)

---

[English](FAQ) · [Español](ES-FAQ) · [Português](PT-FAQ) · [Italiano](IT-FAQ) · **Deutsch** · [Français](FR-FAQ) · [Русский](RU-FAQ) · [한국어](KO-FAQ)

_Zero to Apex 0.8.3 - page reviewed 2026-12-22._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
