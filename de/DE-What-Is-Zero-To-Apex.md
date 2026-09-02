# Was Zero to Apex ist

Zero to Apex ist ein Karrieremodus für Automobilista 2: eine eigenständige App, die neben dem Spiel läuft, dich ohne Vertrag und mit null Reputation anfangen lässt und dich jeden Schritt verdienen lässt. Der erste Bildschirm des Einrichtungsassistenten nennt es *A living career layer for Automobilista 2*.

## Was er hinzufügt und was er in Ruhe lässt

Autos, Strecken und das Fahren hat AMS2 längst. Was es nicht hat, ist ein Grund, ausgerechnet dieses eine Rennen zu bestreiten und nicht ein anderes. Genau das steuert Zero to Apex bei:

- Einen Kalender, der nur vorwärts läuft. **Race** (der Rennkalender) breitet die Saison Tag für Tag aus, unter der Zeile **Continuous clock · manage your schedule**, und ein Datum, das hinter dir liegt, bleibt hinter dir.
- Verträge. Teams bieten dir Cockpits an, du verhandelst sie, und du erfüllst entweder das Ziel oder du verlierst das Cockpit.
- Geld. Jedes Rennen hat ein Startgeld und ein Preisgeld, und du kannst eine Saison ärmer beenden, als du sie begonnen hast.
- Eine Leiter aus sieben Stufen, von **Karting & Club** bis hinauf zu **Works**, und Schranken, die entscheiden, welche Serie dich hereinlässt.
- Ein Fahrerlager, das sich von selbst bewegt. Die KI-Fahrer haben Verträge, wechseln die Teams, treten zurück und werden befördert, ob du zusiehst oder nicht.

Am Fahren ändert sich nichts. Jedes Rennen ist ein ganz normales AMS2-Rennen, in deinem eigenen Spiel, mit deinem Lenkrad, deinen Hilfen und deinem Setup. Die App schreibt das Rennen für dich in das Custom Race des Spiels, geht dann aus dem Weg und liest das Ergebnis zurück, wenn du fertig bist.

## Ein Rennwochenende von vorn bis hinten

Vor all dem steht ein einziges Rennen. In einer neuen Karriere hat **Race** noch keinen Kalender: Im Reiter steckt nur ein **Calibration race**, Auto und Kurs bereits festgelegt, und ein einziger Knopf, **Start calibration**. Fahre es, und der Kalender erscheint.

1. Öffne **Race**. Die Läufe sind nach Tagen gruppiert. Jede Karte trägt die Klasse, den Kurs, die Distanz, die Feldgröße und einen goldenen **PRIZE**-Chip; eine gesperrte Karte sagt, was ihr fehlt, in Worten wie **Requires superlicense** oder **Requires DLC**. Drücke **ENTER →**.
2. Der Vorstartbildschirm rechnet dir das Wochenende vor. Über **RACE LENGTH** kürzt du die Distanz, das Kostenfeld zeigt die **estimated total race cost**, und du wählst das Auto: eines aus **YOUR GARAGE** oder eines aus **AVAILABLE FOR THIS EVENT**, das du kaufst (**BUY**) oder mietest (**RENT**). **RACE THIS CAR** startet die Sache.
3. Die App schreibt das Rennen in das Custom Race von AMS2, tritt von selbst zur Seite und sagt dir: **Switch to Automobilista 2 to drive. Your result appears here once the race settles.**
4. Fahre es in AMS2, bis zum Schluss.
5. Sobald der Mod es gewertet hat, meldet die App **Race scored**: *Your result is in. Exit the race in Automobilista 2 to get back to the main menu, and it opens here.* Über die Linie fahren reicht nicht – der Ergebnisbildschirm wartet, bis du wieder im Hauptmenü von AMS2 bist.
6. **Results** geht auf: deine Platzierung, das Geld Zeile für Zeile aufgeschlüsselt, und die Karten **ELO**, **REP** und **EXP**, die zeigen, was das Rennen mit deiner Karriere gemacht hat.

Ein Tag kann mehr als einen Lauf enthalten, und dann schreibt der Kalender **One race per day** darauf: Wenn du in den einen einsteigst, wird der andere zum Ausfall. Alles Übrige – Reparaturen, Sponsorenzahlungen, die Wertung, ob ein Team noch mit dir zufrieden ist – ergibt sich aus diesem Ergebnis, ohne dass du etwas tun musst.

## Zwei Programme, eine Karriere

Die App ersetzt AMS2 nicht und läuft nicht ohne es. Drücke **Play**, und sie startet das Spiel über Steam und verbindet sich damit. Zu einem bereits geöffneten Spiel kann sie sich nicht verbinden: Dann steht auf dem Knopf **Restart AMS2**, und ein Druck darauf erklärt zuerst den Grund – *Windows only reads the overlay file when the game starts, so it has to be restarted. Any race in progress will be lost.* – und macht daraus **Yes, close and restart**. Starte AMS2 also aus der App heraus, nicht aus Steam.

Zwei Dinge müssen in AMS2 stimmen, und die App prüft beide. Das Spiel muss im randlosen Fenster laufen, weil die App das Spielfenster verdeckt, während du deine Karriere verwaltest. Und **Shared Memory** muss in den Optionen des Spiels auf **Project CARS 2** stehen – sonst gilt, was die Warnung sagt: *the mod can't read results or settle your races*.

Beim ersten Start wählt ein fünfstufiger Assistent deine Sprache, findet deine Installation und deinen Benutzerordner des Spiels, prüft den Anzeigemodus, bietet an, Fahrzeugfotos und Streckenkarten aus deiner eigenen Kopie des Spiels zu bauen, und endet bei **Your career**. Die Bilder sind der langsame Schritt, und es ist der eine, den du überspringen kannst: Die App läuft so lange mit Platzhaltern, bis du sie erzeugst, und **Settings** → **Game assets** erledigt das später mit **Regenerate**.

Damit deine Rivalen auf die Strecke kommen, schreibt der Mod eigene KI-Startfelder in deinen AMS2-Benutzerordner und sichert dabei jede Datei, die schon dort lag. Unter **Settings** → **Game files** gibt es den Knopf **Restore originals**, der deine Dateien zurücklegt und die des Mods entfernt – schließe AMS2 vorher, denn das Spiel hält diese Dateien offen, solange es läuft. AMS2 liest die Startfelder nur beim Start, deshalb blendet die App ein Banner mit dem Knopf **Restart AMS2 now** ein, wenn Fahrer die Cockpits wechseln.

Deine Karriere steckt nicht in deinem AMS2-Speicherstand. Sie liegt in einem eigenen Ordner, `%LOCALAPPDATA%\ZeroToApex`, und genau deshalb bringt ein Update des Spiels deinen Fortschritt nicht in Gefahr. Du kannst mehrere Karrieren nebeneinander führen: **Settings** → **Profiles** hält einen Speicherstand pro Profil, im Modus **Career** oder in **Sandbox**, was die App so beschreibt: *everything unlocked from the start plus 10,000,000 CR. No calibration race.*

## Die App, Reiter für Reiter

Oben im Fenster laufen dreizehn Reiter durch, in dieser Reihenfolge.

| Reiter | Wofür er da ist |
|---|---|
| [Der Hub](DE-Hub) | Deine Karriere auf einen Blick: Verträge, Credits, Rating, was ansteht. |
| [Race](DE-Race) | Der Hauptkalender. Hier starten die Rennen. |
| [Der Tree](DE-Tree) | Die ganze Leiter als ein Raster, Disziplin für Disziplin, mit dem, was jede gesperrte Serie verlangt. |
| [Championships](DE-Championships) | Die Saisons, in denen du eingeschrieben bist, die, in die du einsteigen könntest, und die Wertungen. |
| [Rennzeiten](DE-Times) | Jedes Rennen, das du gefahren bist, mit dem kompletten Feld und den Rundenzeiten. |
| [Paddock](DE-Paddock) | Angebote, wer wo und bis wann fährt, und woran du gebunden bist. Drei Unterreiter: **OPPORTUNITIES**, **THE PADDOCK**, **MY CONTRACTS**. |
| [Sponsors](DE-Sponsors) | Deine Sponsorenkarten: die, die auszahlen, und die auf der Bank. |
| [Memories](DE-Memories) | Historische Epochen. Du kommst in eine hinein, sobald dir ein Auto daraus gehört. |
| [Profile](DE-Profile) | Deine vollständige Bilanz: Rating-Band, Weltrangplatz, Karriereverlauf, Superlizenzen. |
| [Inbox](DE-Inbox) | Post von Atenea, deiner Managerin, dazu Angebote, Verlängerungen und Presseinterviews. |
| [Garage](DE-Garage) | Die Autos, die dir gehören. Ein Teamcockpit leiht dir ein Auto; ein eigenes lässt dich auf eigene Faust antreten. |
| [Skins](DE-Skins) | Lackierungen für deine Autos und Pakete, die du ins Spiel installieren kannst. |
| [Settings](DE-Settings) | Schwierigkeit, App-Einstellungen, Profile, Spieldateien und Bildmaterial, dein Konto und das Support-Protokoll. |

Einen Market-Reiter gibt es nicht. Der Fahrermarkt sitzt in **Paddock**, auf dessen erstem Unterreiter **OPPORTUNITIES** – dort kommen die Angebote an, und dorthin schickt dich der Rest der App, wenn er sagt, du sollst sie dir ansehen. [Der Market-Bildschirm](DE-Market) behandelt ihn.

Manche Bildschirme sind keine Reiter und tauchen nur auf, wenn ihr Moment gekommen ist: [Der Vorstartbildschirm](DE-Pre-Race), bevor du hinausfährst, [Der Verhandlungsbildschirm](DE-Negotiation), wenn du auf ein Angebot antwortest, [Tryouts](DE-Tryouts), wenn ein Team dich erst fahren sehen will, [Der Sponsorenshop](DE-Card-Shop) nach einem Podium und [Der Jahreswechsel](DE-Season-Rollover) Ende Dezember.

## Rating und Reputation, und eine Beschriftung, die lügt

Die Karriere läuft auf zwei getrennten Zahlen, und genau hier bleiben die meisten neuen Spieler hängen.

Dein **Rating** ist dein sportliches Niveau. Es beginnt bei 1250, ist immer vierstellig und bewegt sich danach, wen du hinter dir lässt. Deine **Reputation** ist dein Bekanntheitsgrad, gezählt in Punkten. Sie beginnt bei 0, bleibt lange klein und bewegt sich danach, wo du ins Ziel kommst und was du der Presse sagst.

Oben rechts in der App, unter deinem Namen, steht die Beschriftung **REP**, gefolgt von einer vierstelligen Zahl. **Diese Zahl ist dein Rating, nicht deine Reputationspunkte.** Die Beschriftung sitzt an der falschen Stelle und wird korrigiert. Bis dahin liest du diese Ecke als dein Rating; deine Reputationspunkte sind die kleine Zahl in **Paddock** → **OPPORTUNITIES**, unter der Überschrift **REPUTATION**. Das [Glossar](DE-Glossary) stellt beide Skalen nebeneinander, zusammen mit **XP**, was noch einmal eine dritte Zahl ist und die einzige, die deine Karrierestufe anhebt.

## Was er nicht tut

Er fährt nicht für dich und entscheidet dein Rennen nicht. Jedes Ergebnis, das er abrechnet, hast du in AMS2 selbst produziert.

Er schenkt dir keine Inhalte, die dir nicht gehören. Ein Lauf, dessen Autos ein Paket brauchen, das du nicht gekauft hast, ist gesperrt und zeigt **Requires DLC**, mit dem Namen des Pakets daneben. Ein Lauf, dessen *Kurs* zu einem Paket gehört, das dir nicht gehört, ist nicht gesperrt: Er zieht auf einen Kurs um, den du hast, und trägt das Abzeichen **swapped**; wenn du darauf zeigst, erfährst du, auf welchem Kurs er gelaufen wäre und zu welchem Paket der gehört. **Settings** → **Content & DLC** listet auf, was in deiner Installation gefunden wurde.

Er rührt die Autos, Strecken und Physik des Spiels nicht an. Was er in deine AMS2-Ordner schreibt, sind seine eigenen KI-Startfelder, plus die Anzeigeeinstellung, falls du ihn darum gebeten hast – und von beidem behält er eine Sicherung. **Restore originals** gibt die Startfelder zurück.

## Wenn etwas seltsam aussieht

- **„In der Ecke steht REP, aber die Zahl sieht aus wie mein ELO"** – es ist dein Rating. Die Beschriftung ist falsch und wird korrigiert. Deine Reputationspunkte stehen in **Paddock** → **OPPORTUNITIES**, unter **REPUTATION**.
- **„Ich bin über die Linie und die App wartet immer noch"** – wenn dort **Race scored** steht, verlasse die Session in AMS2 und geh zurück ins Hauptmenü des Spiels: Dort öffnet sich der Ergebnisbildschirm. Wenn überhaupt nie etwas gewertet wird, prüfe **Shared Memory** in den AMS2-Optionen. Dort muss **Project CARS 2** stehen, und nach der Änderung braucht das Spiel einen Neustart.
- **„Ich habe AMS2 aus Steam gestartet und die App verbindet sich nicht"** – zu einem Spiel, das bereits lief, kann sie sich nicht verbinden. Der Knopf wird zu **Restart AMS2**; drücke ihn zweimal, dann schließt er AMS2 und startet es für dich neu. Beim nächsten Mal drückst du zuerst **Play** in der App.
- **„Auf der Strecke stehen andere Fahrer als in der App"** – AMS2 liest die Startfelder nur beim Start. Starte das Spiel neu; die App blendet ein Banner mit dem Knopf **Restart AMS2 now** ein, wenn das der Grund ist.
- **„Die App sagt, meine AMS2-Version werde nicht unterstützt"** – ein Spiel-Update ist vor einem Mod-Update gelandet. Suche lieber nach einem Mod-Update, statt es zu erzwingen: Auf einer nicht geprüften Version kann das Spiel abstürzen.
- **„Ich gewinne dauernd Rennen, die ich nie gefahren bin"** – in **Settings** ist **Race simulation (debug)** eingeschaltet, und solange das so ist, sitzt ein **SIM**-Chip in der oberen Leiste. Das erfindet in wenigen Sekunden ein Ergebnis, damit sich der Karrierefortschritt testen lässt, und lässt das Fahren komplett weg.
- **„Ein Lauf sagt, er finde woanders statt, und ich glaube, er ist gesperrt"** – ein **swapped**-Abzeichen ist keine Sperre. Der Lauf findet statt, auf einem Kurs, der dir gehört, weil der aus dem Kalender zu einem Paket gehört, das du nicht hast. Ein gesperrter Lauf zeigt stattdessen **Requires DLC**.
- **„Die App verdeckt mein Spielfenster"** – das ist der Verwaltungsmodus, und deshalb muss AMS2 im randlosen Fenster laufen. Sobald ein Rennen startet, tritt sie von selbst zur Seite.

## Siehe auch

- [Voraussetzungen und Kompatibilität](DE-Requirements-And-Compatibility)
- [Installation](DE-Installing)
- [Die Verbindung mit AMS2](DE-Linking-With-AMS2)
- [Erforderliche AMS2-Einstellungen](DE-Required-AMS2-Settings)
- [Deinen Fahrer anlegen](DE-Creating-Your-Driver)
- [Das Kalibrierungsrennen](DE-The-Calibration-Race)
- [Dein erstes Rennen, von Anfang bis Ende](DE-Your-First-Race-Start-To-Finish)
- [Glossar](DE-Glossary)
- [Die Leiter und der Zugang zu den Serien](DE-The-Ladder-And-Series-Access)
- [Wo dein Speicherstand liegt](DE-Where-Your-Save-Lives)
- [Bekannte Grenzen](DE-Known-Limitations)

---

[English](What-Is-Zero-To-Apex) · [Español](ES-What-Is-Zero-To-Apex) · [Português](PT-What-Is-Zero-To-Apex) · [Italiano](IT-What-Is-Zero-To-Apex) · **Deutsch** · [Français](FR-What-Is-Zero-To-Apex) · [Русский](RU-What-Is-Zero-To-Apex) · [한국어](KO-What-Is-Zero-To-Apex)

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
