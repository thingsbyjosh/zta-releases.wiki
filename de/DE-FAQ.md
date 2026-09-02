# Häufige Fragen

Kurze Antworten auf das, was am häufigsten gefragt wird, jeweils mit einem Verweis auf die Seite, die es ausführlich behandelt.

## Das REP in der Ecke ist dein Rating

Unter deinem Namen, oben rechts auf jedem Bildschirm, druckt die App **REP** und eine vierstellige Zahl. Diese Zahl ist dein Rating: dein sportliches Niveau, das, woran ein Team dich misst. Es sind nicht deine Ruf-Punkte. Die Beschriftung sitzt an der falschen Stelle. Sie wird korrigiert, und bis dahin solltest du diese Ecke als dein Rating lesen.

Deine Ruf-Punkte sind eine andere Zahl. Sie starten bei 0, bleiben lange zwei- oder dreistellig und stehen unter **Paddock** → **OPPORTUNITIES** (Fahrerlager → Gelegenheiten), unter der Überschrift **REPUTATION**. Nach einem Rennen legt **Results** (Ergebnisse) dir beide gleichzeitig vor, als **ELO**-Karte und als **REP**-Karte, jeweils mit Wert vorher, Wert nachher und Veränderung. Dieses Paar ist der schnellste Beweis, dass es zwei Dinge sind.

Zu wissen, welche Zahl welche ist, entscheidet darüber, wie du eine Anforderung liest. Ein Angebot mit **REPUTATION REQUIRED** und einer vierstelligen Zahl verlangt Rating – vergleich es also mit der Ecke. Ein Cockpit, das mit **Requires Title reputation (REP 400)** gesperrt ist, verlangt Ruf-Punkte – vergleich es also mit der **REPUTATION**-Anzeige. Ein Angebot, das 1400 will, während die Anzeige 85 zeigt, ist nicht kaputt: Das sind zwei verschiedene Skalen.

Keine der beiden Zahlen öffnet Kategorien. Das tut deine Karrierestufe, und XP ist das Einzige, was sie anhebt. [Glossar](DE-Glossary) trennt alle vier und sagt, was jede davon bewegt.

## Vor der Installation

Du brauchst Windows 10 oder 11 in 64 Bit und Automobilista 2, über Steam gekauft und mindestens einmal gestartet, damit das Spiel seinen Benutzerordner angelegt hat. Linux, Proton und das Steam Deck werden nicht unterstützt und nicht getestet. [Voraussetzungen und Kompatibilität](DE-Requirements-And-Compatibility) erklärt, warum diese Antwort härter ausfällt als „ist doch nur eine Windows-App".

Du brauchst nicht jedes DLC. Im **Tree** (Karrierebaum) tragen 27 der 102 Karten die violette Markierung **DLC**, die anderen 75 Kategorien laufen auf Inhalten, die das Spiel dir ohnehin mitgibt. Eine fehlende Strecke streicht keinen Lauf, sie verlegt ihn, und die Karte in **Race** (Rennen) sagt das mit **⇄ swapped**; eine Kategorie ohne nutzbares Auto sperrt dagegen, mit **Requires DLC** und dem Namen des Pakets. [DLC und fehlende Inhalte](DE-DLC-And-Missing-Content)

Triple-Screen-Systeme werden unterstützt. Was ein Triple-Screen-System aufhält, ist fast immer der Anzeigemodus dahinter, denn solche Systeme stehen meist auf Vollbild, und der Schritt **Display requirement** im Einrichtungsassistenten wird erst grün, wenn er das randlose Fenster liest. **Fix it for me** setzt das bei geschlossenem Spiel.

Scanner reagieren gelegentlich auf die App, denn dir einen Karrieremodus zu geben heißt, sich an das laufende Spiel zu hängen. Der Download ist signiert, und zu jeder Veröffentlichung erscheint eine Liste von SHA-256-Prüfsummen, du kannst die Datei also vor dem Ausführen prüfen. Entscheidest du dich für eine Ausnahme, decken zwei Ordner alles ab, was der App gehört: der Ordner, in den du installiert hast, und `%LOCALAPPDATA%\ZeroToApex`. [Installation](DE-Installing) hat die vollständige Reihenfolge, Quarantäne zuerst. Der Virenscanner hat einen eigenen Bildschirm, **AMS2 bridge could not start**, er ist also nie die Ursache für eine Zeitüberschreitung beim Start.

Alles, was die Karriere tut, ist Einzelspieler. Dein Rennen wird in das eigene Custom Race von Automobilista 2 geschrieben und das Ergebnis von dort zurückgelesen, nichts davon berührt also Online-Lobbys, und es sind weder Koop noch eine geteilte Karriere geplant. [Bekannte Grenzen](DE-Known-Limitations)

## Die App muss das Spiel starten

Drück **Play**. Die App legt ihre Brückendatei in deinen Automobilista-2-Ordner, startet das Spiel über Steam und bleibt mit ihm im Gespräch. Startest du AMS2 selbst, aus Steam oder über eine Verknüpfung, bekommst du schlichtes, unmodifiziertes AMS2: Windows liest diese Datei nur beim Start des Spiels, ein bereits laufendes Spiel lässt sich also nachträglich nicht anbinden. Es gibt keine Einstellung, die das ändert, und der Knopf bietet stattdessen **Restart AMS2** an. [Die Verbindung mit AMS2](DE-Linking-With-AMS2)

Zwei Einstellungen im Spiel müssen stimmen. **Shared Memory** muss in den Systemoptionen des Spiels auf **Project CARS 2** stehen, danach ein Neustart – ohne das sieht der Mod dein Rennen weder starten noch enden, es wird also nichts gewertet. Und AMS2 muss im randlosen Fenster laufen, denn die App legt sich über das Spielfenster, während du deine Karriere verwaltest, und gibt den Bildschirm frei, wenn du fährst. Der Einrichtungsassistent prüft beides. [Erforderliche AMS2-Einstellungen](DE-Required-AMS2-Settings)

**AMS2 didn't start in time.** ist nicht das Ende des Versuchs. Die App wartet rund zwei Minuten, und die üblichen Ursachen liegen bei Steam: ein Update, ein Shader-Aufbau nach einem Spiel-Patch, eine kalte Festplatte oder das Startfenster von Steam, das offen steht und auf eine Antwort wartet, die niemand gegeben hat. Lass die App offen – sie verbindet sich selbst, sobald das Spiel endlich antwortet.

**Connecting…** über eine Weile heißt für sich genommen nichts, denn AMS2 braucht weit mehr als ein paar Sekunden bis zu seinem Hauptmenü, im VR noch länger. Nimm es erst als echtes Problem, wenn das Spiel schon eine Weile in seinem Hauptmenü steht. Die eine Ursache, die man kennen sollte: Nur eine Kopie des Spiels kann die Verbindung halten – bei zwei offenen AMS2 verbindet sich keine. [Fehlersuche](DE-Troubleshooting)

## Das Rennen aufbauen

Während der Mod dein Rennen schreibt, lass Maus, Tastatur und Lenkrad in Ruhe, bis sich die Abdeckung hebt. Ein Klick von dir landet im selben Menü und macht es zunichte. Und dann lies die Plakette, statt sie nur zu streifen.

| Plakette | Was zu tun ist |
|---|---|
| **ALL SET** | Starten. Mehrere Werte erscheinen erst auf dem Custom-Race-Bildschirm, wenn das Rennen lädt – also nichts „korrigieren". |
| **CHECK THE SETUP** | Ein Teil ist nicht angekommen, und die Zeile darunter nennt die Gruppen. Stehen dort **CAR** oder **TRACK**, ist das Rennen nicht das, was dein Kalender sagt. Zurückgehen und neu starten. |
| **SHARED MEMORY OFF** | Dieses Rennen wird überhaupt nicht gewertet. Stell die Einstellung in AMS2 richtig und starte das Spiel neu, bevor du fährst. |

Drei Dinge sorgen dafür, dass ein Aufbau nur halb ankommt: ein im Spiel aktives Preset, das die Streckenliste filtert und seine eigenen Regeln in denselben Bildschirm schreibt, in den der Mod schreibt; ein Auto oder eine Strecke, die du zwischen zwei Starts von Hand in den Menüs des Spiels geändert hast; und, im VR, ein Desktop-Fenster, das minimiert oder verdeckt ist, während der Mod es steuert. An einem Multiclass-Wochenende ist es zu erwarten, dass **RIVALS** anders zurückgelesen wird – das Spiel übernimmt dort, wie die Autos auf die Klassen verteilt werden.

Die Zahl, die darüber entscheidet, wie lange du unterwegs bist, ist die große unter **RACE LENGTH** und nicht die Überschrift des Laufs: Ein Sechs-Stunden-Lauf bei 25 % ist immer noch anderthalb Stunden. Ein Kalenderrennen zu kürzen kostet dich nichts, denn der Preis ist der Preis des Laufs, egal welche Distanz du fährst. Sonderveranstaltungen sind die Ausnahme und sagen das unter den Knöpfen. Ist die Auswahl ausgegraut, achte auf die goldene Sperrmarkierung in der Kopfzeile: **ASSESSMENT: ALL FIXED**, **TRYOUT: TEAM CAR** und ein angenommener Ersatzeinsatz legen die Länge fest, **SET BY CONTRACT** und **CHAMPIONSHIP LIVERY** nicht. [Wetter und Rennformat](DE-Weather-And-Race-Format) · [Der Vorstartbildschirm](DE-Pre-Race)

## Ergebnisse, die nicht ankommen, und Ergebnisse, die falsch aussehen

Die Linie zu überqueren und das Rennen zu verlassen sind zwei Schritte, und die App wartet auf den zweiten. Lies den Titel auf dem Wartebildschirm: **Race launched** heißt, das Rennen ist noch nicht gewertet; **Race scored** heißt, dein Ergebnis existiert und wartet darauf, dass du die Sitzung verlässt und ins Hauptmenü des Spiels zurückkehrst.

Ein Rennen, das gar nicht gezählt hat, liegt fast immer an **Shared Memory**. Vor dem Start hätte die Plakette im Spiel **SHARED MEMORY OFF** gezeigt. Die andere Ursache ist ein Rennen, das nicht das ist, was die App aufgebaut hat – änderst du Strecke oder Klasse in den Menüs des Spiels, nachdem der Mod dein Rennen geschrieben hat, wird das Ergebnis verworfen. Das gilt auch für das Kalibrierungsrennen, weshalb es immer wieder verlangt werden kann, obwohl du es gefahren bist.

In die Garage zurückzukehren ist eine Aufgabe, du bekommst also **DNF** statt der Position, auf der du unterwegs warst. Bist du früh fertig, nimm das spieleigene **Simulate to end**, bevor du die Sitzung verlässt. Strafen werden überhaupt nicht gelesen: Der Mod beobachtet Kontakte, gestrichene Runden, schwarze Flaggen und Schäden – eine Strafe fürs Rasen in der Boxengasse erreicht dich also nur über die Position, auf der du ins Ziel kommst, und eine Zeitstrafe, die das Spiel nach der Zielflagge verhängt, kommt zu spät, um gesehen zu werden. [Dein Ergebnis lesen](DE-Reading-Your-Results) · [Bekannte Grenzen](DE-Known-Limitations)

**P0** und null Punkte in einer Meisterschaft, der du beigetreten bist, ist keine gelöschte Saison. **MY CHAMPIONSHIPS** zeigt deinen Platz in der Serientabelle, und in dieser Tabelle stehst du erst, wenn ein Lauf der Serie abgerechnet ist. In **Times** (Zeiten) heißt ein Strich unter **GAP** „hier kein verlässlicher Abstand" und nie „überrundet", und das Protokoll behält deine letzten 80 Rennen. [Championships](DE-Championships) · [Rennzeiten](DE-Times)

## Geld

Du startest mit 20.000 Credits. Pleite zu sein beendet keine Karriere: Der Kontostand kann nicht unter null fallen, der Startknopf wird zu **Need · Cr N** und tut dann schlicht nichts, und die Versicherungsprämie der Saison wird übersprungen statt berechnet und später nachgeholt, wenn du sie decken kannst.

Ein Auto kannst du nicht verkaufen. **Garage** markiert alles, was du besitzt, mit **◆ Collectible**, und es gibt nirgends eine Verkaufsfunktion. Sponsorenkarten sind das Einzige, was du wieder zu Credits machen kannst, zu 40 % dessen, was du hineingesteckt hast – und eine Karte während einer Verhandlung an ein Team zu geben, vernichtet sie für nichts, also verkaufen statt verschenken, wenn du Geld brauchst.

Der Sponsorenshop ist kein Reiter. Er ist ein Schritt nach **Results** und öffnet nur, wenn du in deiner Klasse unter den ersten drei landest. Einen, den du übergangen hast, wartet auf dich: **Sponsors** trägt **Shop pending from your last race — Open**, bis du ihn nutzt. [Der Sponsorenshop](DE-Card-Shop) · [Sponsorenkarten](DE-Sponsor-Cards)

Zwei Rechnungen werden verwechselt. Der **Deductible** (die Selbstbeteiligung) in **Results** ist dein Eigenanteil an den Reparaturen dieses Wochenendes, und er wächst damit, wie hart das Auto getroffen wurde. Die **Insurance premium** (Versicherungsprämie) beim **Season end** ist die jährliche, einmal fällig für jeden Vertrag, den du zum Jahreswechsel hältst – auch für ein in der Wechselperiode unterschriebenes Cockpit, das noch keinen Lauf gefahren ist, weshalb Schaden so aussehen kann, als wäre er für ein nie gefahrenes Auto berechnet worden.

Eine Serie, die sich anfühlt, als zahle sie nichts, hat meist ein Auto-Problem und kein Preisgeld-Problem. Die historischen Kategorien und die Spitzenprototypen laufen mit Absicht auf schmalen Preisgeldern: Dort zu mieten kann mehr kosten, als Gewinnen einbringt, und dieselbe Serie wird in einem eigenen Auto profitabel. Dieselbe Rechnung lohnt sich vor einer Sonderveranstaltung, wo das Preisgeld im Verhältnis zur gewählten Renndistanz schrumpft, die Miete aber nicht. [Geld](DE-Money) · [Special Events](DE-Special-Events)

## Verträge, Angebote und Kalender

Es gibt keinen Market-Reiter. Die Angebote stehen unter **Paddock** → **OPPORTUNITIES**, und jeder „sieh dir die Angebote an"-Knopf in der App führt dorthin.

Zwei Knöpfe sagen „bewerben" und tun das Gegenteil voneinander. **Apply** bei einem Cockpit in **THE PADDOCK** meldet dich für den Wettbewerb darum an: Es kostet nichts, unterschreibt nichts und wird im Dezember entschieden – deshalb kannst du dich auch auf ein Cockpit bewerben, dessen Anforderung du nicht erfüllst. **APPLY** innerhalb eines Angebots unterschreibt den Vertrag auf der Stelle, und es ist derselbe Knopf, der **ACCEPT CONTRACT** heißt, wenn das Team auf dich zugekommen ist. Eine Ablehnung wird immer auf dem Bildschirm benannt – **The signing window is closed**, **You can't cover this seat's buy-in**, **You need this championship's superlicense first** und so weiter. [Angebote](DE-Offers) · [Verhandeln](DE-Negotiating)

Teams unterschreiben nur zwischen dem 1. September und der Entscheidungswoche am 15. Dezember, und in diesem Zeitraum stellen sie für die kommende Saison ein. Unterschreibst du im Oktober, beendest du das laufende Jahr in dem Cockpit, das du schon hast. Dein erstes Karrierejahr ist die Ausnahme: Es beginnt in der Vorsaison mit bereits offener Wechselperiode, und seine Entscheidungswoche fällt auf den 15. Februar. Außerhalb der Wechselperiode ist **OPPORTUNITIES** absichtlich leer und sagt das auch.

Die Uhr läuft nur, wenn du sie bewegst, und sie läuft nie rückwärts. Einen Lauf zu fahren setzt das Datum auf diesen Lauf; alles andere geht über einen Sprung, der dir sagt, was du verpassen wirst, bevor er irgendetwas bewegt. Ein verpasster Lauf, für den du eingeschrieben warst, ist ein DNF in der Wertung, und unter Vertrag kostet er Rating und zählt am Jahresende gegen dich.

Einen Vertrag zu kündigen beendet das Geschäft, nicht die Einschreibung. Diese Läufe bleiben bis zum Jahreswechsel in deinem Kalender, und sie auszulassen schreibt weiterhin ein DNF. Jeder Vertrag hat seinen eigenen Knopf **Terminate contract** unter **MY CONTRACTS**; es gibt keinen einzelnen Knopf, der alle beendet. Zwei Läufe am selben Tag an verschiedenen Strecken kollidieren, und einer davon wird zum DNF, welchen du auch fährst – der Dialog **Schedule conflict** sagt das, bevor du startest. Unter jedem unterschriebenen Vertrag gehören Auto und Lackierung dem Team, markiert mit **SET BY CONTRACT** auf dem Vorrennen-Bildschirm. [Verträge](DE-Contracts) · [Der Fahrermarkt](DE-The-Driver-Market) · [Die Uhr und der Kalender](DE-The-Clock-And-The-Calendar)

## Die KI und das Feld um dich herum

**Career pace** (das Karrieretempo), die Wahl zwischen Easy, Normal und Hard beim Anlegen der Karriere, skaliert Geld, REP und XP um ein Viertel nach oben oder unten. Die KI berührt es nicht. Es ist für die Lebensdauer dieser Karriere festgelegt, und **Settings** zeigt es nur zum Lesen.

Das KI-Niveau ist ein eigener Block in **Settings**, auf der spieleigenen Skala von 70 bis 120. **Medium** geht nie unter 80, weil 80 die Untergrenze seines Bandes ist; **Easy** ist die Voreinstellung, die darunter läuft, und **Adaptive** und **Fixed** reichen beide bis 70. Bei einer Voreinstellung stammt die Zahl aus dem Niveau der Serie, in die du einsteigst, eine Serie auf niedrigem Niveau bleibt also mild, wie hoch das Band auch reicht – **Fixed** ist der Modus, der überall genau die Zahl fährt, die du einträgst. Nichts am Jahreswechsel hebt irgendetwas davon an.

Bei **Adaptive** ist die große Zahl auf der Karte dein Niveau – der Durchschnitt über deine Kategorien plus dein **Manual trim** –, während ein Rennen mit der eigenen Zahl dieser Kategorie läuft, weshalb App und Spiel sich widersprechen können. Fahr über die Zahl und lies **BY CATEGORY**.

Aggression auf **Low** entschärft das Feld nicht. Sie senkt, wie hart alle angreifen und verteidigen; der als aggressiv angelegte Rivale ist immer noch das aggressivste Auto da draußen, und oberhalb von **Medium** ebnet das Spiel jeden Fahrer auf denselben Wert ein. Ein Rennen ignoriert die Einstellung völlig: Ein **Superlicense Test** läuft immer auf Maximum. [Schwierigkeit und adaptive KI](DE-Difficulty-And-Adaptive-AI)

Die Fahrer auf der Strecke sind die, die das Spiel beim Start gelesen hat. Wenn eine Unterschrift oder ein Rücktritt sie veralten lässt, sagt die App das mit **The grids on track are out of date** und einem Knopf **Restart AMS2 now**. Erkennst du die Namen überhaupt nicht, wurde das Startfeld verworfen statt veraltet gelassen, und der übliche Grund ist ein Lackierungspaket, das die Lackierungen umbenannt hat, auf die das Startfeld zeigt. Deine eigenen Custom-AI-Dateien werden nie zerstört: Beim ersten Zugriff auf eine Klasse legt der Mod deine Datei beiseite und behält sie, und **Restore originals** gibt sie alle zurück. Diese Wiederherstellung hält bis zum nächsten Start, denn **Play** schreibt die Startfelder erneut. [Gegner und Startfelder](DE-Rivals-And-Grids)

## Inhalte, Skins und Veranstaltungen

Ein Auto, das beim ersten Verbinden aus der **Garage** verschwindet, wurde nicht gelöscht. Bevor AMS2 einmal neben der App gelaufen ist, wird nichts gefiltert; beim ersten Auslesen deiner Installation fällt heraus, was du nicht nutzen kannst. **Settings** → **Content & DLC** → **Manage** nennt das Paket und welcher der drei Gründe zutrifft – **Not detected**, **Not in your Steam account** oder eine Zeile, die du selbst auf **Off** gestellt hast. [Garage](DE-Garage) · [DLC und fehlende Inhalte](DE-DLC-And-Missing-Content)

Ein Skin-Paket, das kein **INSTALLED** anzeigt, wird nach den Lackierungen beurteilt, die es in deinem Spiel findet, nicht nach der abgelegten Datei. Starte zuerst AMS2 neu, denn das Spiel liest Lackierungen nur beim Start. Ein installiertes 7-Zip zählt nur fürs Entpacken des Archivs, und die App sagt ausdrücklich, wenn es fehlt. [Skins](DE-Skins) · [Lackierungen und Skin-Packs](DE-Skins-And-Liveries)

Sonderveranstaltungen laufen nach der echten Uhr und nicht nach deinem Karrieredatum, die Uhr vorzustellen öffnet oder schließt also keine. Anklickbar ist nur eine Karte mit **LIVE**; **NEEDS {PRODUCT}** heißt, dass die Veranstaltung auf Inhalten läuft, die du nicht besitzt, und sie öffnet sich von selbst, sobald du sie hast; ein schraffierter Schleier **SUPPORTER CONTENT** schickt dich zu Patreon statt ins Rennen. Die Credits sind die einzige vorab angekündigte Belohnung – der REP-Anteil taucht in **Results** auf, und die XP sind mit Absicht klein, denn eine Veranstaltung wird wie ein Einstiegsrennen gewertet. [Special Events](DE-Special-Events)

## Im Headset

Zwei Schalter werden verwechselt. **Game launch mode** ist das, was das Spiel im VR startet – **Flat** oder **VR**, daneben die Runtime-Wahl als **SteamVR**, **Oculus VR** oder **Choose in Steam**. **VR overlay panel** ist etwas anderes: das schwebende Panel, das die App im Headset zeigt. Das Panel auszuschalten hindert dich nicht daran, im VR zu spielen, und es einzuschalten ist nicht das, was VR zum Laufen bringt.

Das Panel startet, wenn du **Play** drückst, nicht wenn du die App öffnest – die Reihenfolge, die funktioniert, ist also: **Play** drücken, dann das Headset aufsetzen, während das Spiel lädt. Es klappt in den Menüs aus und zieht sich während der Fahrt zurück, und auf der Strecke holt es nichts zurück. **Choose in Steam** ist der Weg, den die Kompensation für Motion-Rigs braucht, und dieser Weg aktiviert nichts im Headset, weil die App nicht wissen kann, welche Option du im Startfenster von Steam angeklickt hast. [Im VR spielen](DE-Playing-In-VR) · [Ohne Maus navigieren](DE-Navigating-Without-A-Mouse) · [Fehlersuche im VR](DE-VR-Troubleshooting)

## Dein Spielstand, Updates und Hilfe

Deine Karriere liegt in `%LOCALAPPDATA%\ZeroToApex`, nicht in deinem AMS2-Spielstand, und Updates rühren sie nie an. Du kannst drei Karrieren gleichzeitig halten, eine je Steckplatz, jede mit eigenem Geld, eigenen Verträgen und eigener Schwierigkeit je Kategorie. Sicher eine, indem du das Spiel schließt und ihren Ordner aus dem Spielstandordner herauskopierst. [Wo dein Speicherstand liegt](DE-Where-Your-Save-Lives)

Die App sucht bei jedem Öffnen nach einer neuen Version. **Later** blendet dieses Fenster nur bis zum nächsten Öffnen der App aus und lehnt nicht dauerhaft ab, und **Install now** lädt herunter, installiert und startet die App für dich neu. Starte danach auch AMS2 neu, damit das Spiel die Startfelder neu einliest. [Versionen und Updates](DE-Versions-And-Updates)

Eine Deinstallation lässt deine Karrieren in Ruhe, es sei denn, du setzt auf der Bestätigungsseite des Deinstallationsprogramms den Haken bei **Delete the application data**. Sie stellt deine ursprünglichen KI-Dateien zurück und entfernt die Datei, über die sie sich einklinkt; was sie bewusst nicht anfasst, ist der Lackierungsordner des Spiels, denn diese Lackierungen sind Spielinhalte, und dort liegen auch die Pakete anderer Leute. [Aktualisieren und deinstallieren](DE-Updating-And-Uninstalling)

Die App gibt es auf Englisch und Spanisch, umgeschaltet mit dem Knopf **EN**/**ES** in der oberen Leiste. [Bei deiner Sprache helfen](DE-Helping-With-Your-Language) behandelt, wie eine weitere Sprache dazukommt.

Wenn du etwas meldest, sind die anzuhängenden Dateien die hinter **Settings** → **Support** → **View log**, und die zu nennende Version steht unter **Settings** → **Updates** als **Current version:**. Jeder Startversuch, jede Abbuchung, jede Änderung der Schwierigkeit und jede abgerissene Verbindung wird in diesen Ordner geschrieben. [Einen Fehler melden](DE-Reporting-A-Bug)

## Wenn etwas nicht stimmt

- **„Ich gewinne jedes Rennen, ohne zu fahren, und die Ergebnisse sehen falsch aus"** – **Race simulation (debug)** ist an. Achte auf die gelbe Markierung **SIM** in der oberen Leiste; der Schalter steht in **Settings** → **App preferences**, mit einer Kopie auf dem **Play**-Bildschirm.
- **„Meine Reiter sind verschwunden"** – sie blenden sich aus, während ein Rennen gestartet ist. **Back** bringt dich zurück zum **Hub** (der Startseite), und sie kommen wieder, sobald das Ergebnis da ist.
- **„Ich hänge auf dem Hände-weg-Bildschirm fest"** – er blockiert nie: Er zählt herunter und startet das Rennen selbst, und **Continue** überspringt ihn. Was hängt, liegt dahinter, im Spiel.
- **„Ich habe ein DNF für ein Rennen bekommen, das ich nie bestritten habe"** – du warst dafür eingeschrieben. Ein Vertrag schreibt dich beim Unterschreiben für die ganze Saison ein, und die Einschreibung überlebt den Vertrag.
- **„Zwei Rennen liegen Tage auseinander und die App nennt es eine Kollision"** – ein Lauf belegt sein Wochenende, nicht nur seinen Tag, und je größer die Kategorie, desto mehr vom Wochenende nimmt er.
- **„Ich habe in derselben Wechselperiode zwei Cockpits unterschrieben und sie kollidieren das ganze Jahr"** – die Kollisionsmarkierung auf einem Angebot vergleicht nur mit Saisons, für die du bereits eingeschrieben bist, und ein in der Wechselperiode unterschriebenes Geschäft ist erst zum Jahreswechsel eingeschrieben. Lies stattdessen die Warnungen in **Race** und **Championships**.
- **„Ich kann meine Lackierung nicht mehr wählen"** – ein Vertrag legt Auto und Lackierung fest. Die Kopfzeile vor dem Rennen sagt **SET BY CONTRACT**.
- **„Die Wertung zählt mich doppelt"** – die Tabellen laufen unter dem Namen, den das Spiel meldet, nicht unter dem auf deiner Fahrerkarte, eine Umbenennung teilt sie also, bis das nächste Rennwochenende sie wieder zusammenführt.
- **„Ich habe die Superlizenz und die Läufe sind trotzdem gesperrt"** – diese Meisterschaft ist zusätzlich ein geschlossenes Feld. Die Lizenz öffnet ihre Angebote; das Cockpit kommt weiterhin aus einem Vertrag. [Superlizenzen](DE-Superlicenses)
- **„Ein Kalenderlauf verweigert den Klick"** – achte auf **By invitation**, **Requires superlicense**, **Requires DLC** oder **One race per day** auf der Karte.
- **„P4 steht unter P3"** – korrekt. Prototypenklassen zählen abwärts, P4 ist also die Einstiegsklasse. Lies das Niveau an der Spalte im **Tree** ab.
- **„Jedes Auto in der App sieht gleich aus"** – die Autofotos werden aus deiner eigenen Kopie des Spiels gebaut und du hast diesen Schritt übersprungen. **Settings** → **Game assets** → **Regenerate**.
- **„In jedem Rennen fährt ein Safety Car"** – **Safety car / Full Course Yellow** steht standardmäßig auf **On** und erzwingt die Regel im ganzen Kalender. **Off** nimmt sie heraus.
- **„Meine Reifen nutzen sich nie ab"** – **Tyre wear** steht auf **Off**, es läuft also deine eigene Einstellung aus Automobilista 2. Mit **On** läuft ein Rennen über die volle Distanz mit echtem Verschleiß.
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

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
