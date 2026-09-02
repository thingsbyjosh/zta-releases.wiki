# Bekannte Grenzen

Was Zero to Apex nicht kann – und was es auf eine Art tut, von der du lieber jetzt erfährst, als sie mitten in einer Saison zu entdecken.

## Die App muss das Spiel starten. Daran führt kein Weg vorbei.

Der Mod kommt über eine Datei in Automobilista 2 hinein, die die App vor dem Spielstart in deinen Spielordner legt, und Windows liest diese Datei genau einmal, beim Start. Die Datei liegt nur dort, solange die App offen ist, und sie wird wieder entfernt, wenn du die App schließt.

AMS2, gestartet aus Steam, über eine Desktop-Verknüpfung oder aus dem Spielordner, ist deshalb schlichtes AMS2. Keine Karriere, keine Startfelder von dir, kein aufgezeichnetes Ergebnis, keine Möglichkeit, sich nachträglich anzuhängen. Immer über **Play** gehen.

VR ändert daran nichts. **Game launch mode** (der Startmodus für das Spiel) auf **VR** und die Zeile **VR runtime** darunter – **SteamVR**, **Oculus VR**, **Choose in Steam** – entscheiden nur, *wie* die App das Spiel startet. Sie geben dir keinen Weg, es selbst zu starten und trotzdem verbunden zu sein. Läuft AMS2 schon, wenn du **Play** drückst, wird der Knopf zu **Restart AMS2** und sagt dir den Grund, bevor er irgendetwas schließt: **AMS2 is already open. Windows only reads the overlay file when the game starts, so it has to be restarted. Any race in progress will be lost.**

Es gibt keine Einstellung, um das abzuschalten, und es wird auch keine geben.

## AMS2 liest, was wir schreiben, einmal beim Start

Das Spiel lädt Startfelder, Lackierungen und Karrieredaten beim Start und sieht danach nie wieder nach. Alles, was sich bei laufendem AMS2 ändert, erreicht die Strecke beim nächsten Start und nicht früher. Das ist ein und derselbe Neustart in fünf Verkleidungen:

| Was sich geändert hat | Wo du es siehst | Was es braucht |
|---|---|---|
| Fahrer haben nach einer Unterschrift oder einem Jahreswechsel das Cockpit gewechselt | Banner **The grids on track are out of date** – *Drivers have changed seats since AMS2 started. The game only reads the grids when it launches, so restart it to race against the new line-ups.* | **Restart AMS2 now**, auf dem Banner |
| Du hast eine Lackierung installiert | **Installed — restart AMS2 to see it** | Neustart |
| Du hast **Most cars on track** geändert | **New limit saved. AMS2 reads it when it starts — if the game is open right now, restart it to race with this limit.** | Neustart |
| Du hast das Karriereprofil gewechselt und die Startfelder wurden neu gebaut | **The grids were regenerated for this profile. Restart AMS2 to apply them.** | Neustart |
| Eine neue Sonderveranstaltung wurde veröffentlicht | Sie erscheint unter **Special events**, wenn du die App neu öffnest | Spiel neu starten; die Einladung erreicht deine **Inbox** (dein Postfach) beim nächsten Start |

Sonderveranstaltungen werden bei jedem Öffnen der App abgefragt, nicht nach einem Zeitplan – die App neu zu öffnen ist also das, was sie holt. Ohne Verbindung bleiben die bereits vorhandenen erhalten, und es geht nichts verloren.

## Nur randloses Fenster

AMS2 muss im randlosen Fenstermodus laufen, geprüft im Einrichtungsassistenten, und es gibt weder einen Vollbildmodus noch einen Schalter, um die Anforderung zu umgehen. Wenn Vollbild deiner Maschine mehr Bilder pro Sekunde bringt als der randlose Modus, ist dieser Unterschied der Preis dafür, den Mod überhaupt zu betreiben: Die App legt sich im Verwaltungsmodus über das Spielfenster und gibt den Fokus zurück, wenn du auf Race drückst, und beides funktioniert nicht gegen ein Fenster, das dem Spiel exklusiv gehört.

Dafür bekommst du, dass die App nicht über deinem Rennen zeichnet. Ab dem Moment, in dem ein Rennen startet, ist sie minimiert, und sie kommt erst wieder nach vorn, wenn du zurück im Hauptmenü von AMS2 bist. **Settings** → **Auto-switch focus** (Einstellungen → automatischer Fensterwechsel) schaltet diese Übergabe ab, wenn du die Fenster lieber selbst bewegst. [Erforderliche AMS2-Einstellungen](DE-Required-AMS2-Settings) hat die vollständige Begründung und den Schritt im Assistenten.

## Was der Mod dich während der Fahrt kostet

Der Mod läuft in Automobilista 2, auf demselben Thread, der deine Bilder zeichnet, er ist also nicht umsonst. Zwei Dinge in der App ändern, was er kostet, und beide lohnen sich vor allem anderen:

- **Settings** → **Performance** → **Most cars on track** stutzt große Startfelder auf eine Zahl deiner Wahl. **No limit** lässt sie unangetastet. Es gilt ab dem nächsten Start des Spiels.
- **Low RAM (experimental)**, unten links auf dem **Play**-Bildschirm: *Turn ON if AMS2 freezes for a long time (and its RAM shoots up) when you hit Race. It stops the mod from doing a heavy full-memory scan while the race loads.* Also: einschalten, wenn AMS2 beim Druck auf Race lange einfriert. Das ist für ein langes Einfrieren beim Start gedacht, nicht für einen Hänger während der Fahrt.

Bei einem wiederkehrenden Hänger musst du nicht raten. Wenn ein Bild deutlich länger braucht als vorgesehen, schreibt der Mod es ins Protokoll, samt Aufschlüsselung, welcher Teil seiner eigenen Arbeit die Zeit gefressen hat. **Settings** → **Support** → **View log** (Einstellungen → Support → Protokoll ansehen) öffnet den Ordner. Leg das deiner Meldung bei, und die Ursache kommt mit.

Im VR gibt es noch einen Fall. Das Headset-Panel soll in den Menüs ausklappen und sich während der Fahrt zurückziehen. Ist es überzeugt, du seist noch in den Menüs, spiegelt es das Fenster das ganze Rennen über weiter, und das spürt man als gleichmäßiges Ruckeln. Der übliche Grund ist ein ausgeschaltetes Shared Memory in AMS2, weil der Mod dann ein Rennen nicht von einem Menü unterscheiden kann – [Erforderliche AMS2-Einstellungen](DE-Required-AMS2-Settings) hat die Einstellung.

## Motion-Rigs brauchen das Startfenster von Steam

Werkzeuge zur Bewegungskompensation für ein Motion-Rig brauchen AMS2 im OpenXR-Modus, und Steam bietet diesen Modus nur über sein eigenes Startfenster an. Die direkten VR-Starts der App – **SteamVR** und **Oculus VR** – gehen an diesem Fenster vorbei und erreichen es deshalb nie.

Der Weg dorthin ist **Choose in Steam**, im **Game launch mode** genau so beschrieben: *'Choose in Steam' opens Steam's own launch picker — use it to pick AMS2's OpenXR mode (needed by motion-rig compensation tools).* Die Zeile **VR runtime** beschriftet es mit **Opens Steam's launch picker — OpenXR, motion rigs, OpenComposite**.

Es kostet dich zwei Dinge. Das schwebende Panel im Headset wird auf diesem Weg nicht aktiviert, weil die App nicht wissen kann, welche Option du im Startfenster gewählt hast – du verwaltest deine Karriere also am Monitor. Und die App kann das Fenster nicht für dich beantworten: Lässt du es stehen, läuft der Start in die Zeitüberschreitung und du bekommst **AMS2 didn't start in time.**, während Steam auf einen Klick wartet.

## Die Headset-Tastatur hat keine Umlaute und keine Akzente

Die **On-screen keyboard** (Bildschirmtastatur), mit der du im Headset Fahrer- und Teamnamen tippst, trägt das schlichte lateinische Alphabet, Ziffern, Bindestrich, Punkt und Apostroph sowie **space**, **clear** und **done**. Kein Ñ, keine Akzente, keine Umlaute, und zwar mit Absicht: Jede zusätzliche Reihe ist eine weitere Reihe Tasten, an denen der Blick vorbeigehen kann.

Braucht dein Name ein Zeichen, das nicht darauf ist, tipp ihn am Desktop – bevor du das Headset aufsetzt oder bei geschlossenem Spiel.

## Strafen werden nicht gelesen

Der Mod beobachtet dein Rennen über den Shared-Memory-Kanal von AMS2, und dieser Kanal trägt eine kurze Liste: wo du fährst, gefahrene Runden, ob du einen Unfall hattest, ob eine Runde gestrichen wurde, ob du unter schwarzer Flagge stehst und wie viel aerodynamischen Schaden das Auto trägt. Aus dieser Liste wird das Urteil **Clean race** gebildet.

Strafen stehen nicht darauf. Eine Strafe fürs Rasen in der Boxengasse, eine Durchfahrtsstrafe, eine Stop-and-Go – der Mod sieht keine davon. Keine davon verdirbt dein sauberes Rennen, und keine taucht irgendwo in **Results** auf.

Sie kosten dich trotzdem etwas, aber nur über die Position, auf der du ins Ziel kommst, und nur, wenn das Spiel sie fertig angewendet hat, bevor der Mod nachsieht. Die Wertung, die der Mod aufzeichnet, ist die laufende im Moment des Rennendes. Eine Zeitstrafe, die das Spiel danach auf deine Rennzeit aufschlägt und die die Reihenfolge auf seinem eigenen Ergebnisbildschirm ändert, kommt zu spät, um gesehen zu werden. Der Vorrennen-Bildschirm sagt dasselbe über frühes Aussteigen: *For a clean result, wait until everyone crosses the line.*

## Die Tabellen laufen unter dem Namen, den das Spiel meldet

Meisterschaftswertungen sammeln sich unter dem Namen an, den Automobilista 2 dem Mod für dich gibt – deinem Steam- oder AMS2-Namen –, nicht unter dem Namen auf deiner Fahrerkarte. Die Karte entscheidet, was du auf dem Bildschirm liest; das Spiel entscheidet, unter welchem Namen die Tabellen dich führen.

Passen die beiden nicht mehr zusammen, richtet der Mod das für dich. Benennst du dich auf der Karte um, wandern die Tabellen auf der Stelle mit; änderst du deinen Steam-Namen, wandern sie beim ersten Mal, wenn der Mod den neuen sieht, bevor irgendetwas gewertet wird. So oder so führt er deine Zeilen in jeder Meisterschaftstabelle dieser Karriere zusammen, damit du ein Fahrer bleibst statt zwei zu werden. Das Protokoll hält es fest: *driver renamed … championship table(s) moved with you.*

Zwei Randfälle sollte man kennen. Die Zusammenführung ist eine Zusammenführung: Wo alter und neuer Name beide ein Ergebnis für denselben Lauf halten, überlebt das bessere und das andere ist weg – ohne Rückgängig. Und was wandert, sind die Meisterschaftstabellen, also Punkte und Positionen. Sonst wird nichts angepasst.

## Zwei Rennen, bei denen du nicht beide antreten kannst

Ein Lauf belegt nicht nur seinen Renntag. Er hält einen Block von Tagen um sich herum, und wie breit dieser Block ist, hängt von der Serie ab: Ein Club- oder Kartlauf hält den Tag, an dem er stattfindet, und sonst nichts; ein Regional-, GT- oder Stock-Car-Lauf hält zusätzlich den Vortag; ein Spitzenlauf im Einsitzer hält das ganze Rennwochenende; und ein Lauf über einen vollen Tag oder mehr hält den Großteil der Woche um sich herum. Zwei Läufe kollidieren, wenn sich diese Blöcke berühren – ein Samstagslauf an einer Strecke kann also mit einem Sonntagslauf an einer anderen kollidieren.

Gleicher Tag und gleiche Strecke ist die Ausnahme. Diese beiden kollidieren nur, wenn sich ihre tatsächlichen Laufzeiten überschneiden, und genau das lässt eine echte Doppelveranstaltung an einem Tag bestehen. Und ein Erinnerungsrennen kollidiert nie mit irgendetwas: Es ist freie Zeit.

Man sagt es dir, bevor es dich etwas kostet. **Race** setzt ein **⚠** auf einen kollidierenden Tag, und die Kopfzeile zählt sie: **{n} enrolled · {n} clashes**. Startest du einen, erscheint **Schedule conflict** – *You already have {series} that day. Racing this will mark that race as a DNF. Continue?* –, wobei du **Race anyway** selbst drücken musst. **Championships** markiert den aufgegebenen Lauf als **Clash**, und jedes andere Rennen dieses Tages an einer anderen Strecke wird zu **Elsewhere**, sobald du gefahren bist, denn der Tag ist verbraucht.

Dieses DNF ist keine leere Zeile. In einer Serie, in der du unter Vertrag stehst, zählt es als Lauf, zu dem du nicht erschienen bist: Dein Rating nimmt den Abzug fürs Fernbleiben, das Versäumnis geht in die Bilanz deines Vertrags ein, und genug Versäumnisse zerreißen den Vertrag noch vor Saisonende.

## Kollisionen werden nur gegen die Saison geprüft, in der du bist

Bei einem Angebot in **Market** (dem Fahrermarkt) vergleicht die Markierung **⚠ Calendar conflict** – fahr darüber für **Clashes with: …** – diese Serie mit den Saisons, für die du *bereits eingeschrieben* bist, und zwar anhand des diesjährigen Kalenders und nur mit den Läufen, die noch vor dir liegen.

Während einer Wechselperiode unterschriebene Geschäfte beginnen in der nächsten Saison, und ein in dieser Periode unterschriebenes Cockpit ist erst zum Jahreswechsel eingeschrieben. Zwei in derselben Periode unterschriebene Angebote können also die ganze Saison über miteinander kollidieren, ohne dass eines davon die Markierung trägt. Spät im Jahr, wenn die meisten Läufe hinter dir liegen, hat die Prüfung aus demselben Grund kaum noch etwas zu vergleichen, und die Markierung verstummt.

Gezeichnet wird sie außerdem nur auf Angeboten, die du gerade unterschreiben könntest. Ein Angebot, das für eine spätere Karrierestufe zurückgehalten wird, eines, das du bereits abgelehnt hast, und eines, dessen Rating-Anforderung du nicht erfüllst, zeigen alle nichts.

Bis zum Jahreswechsel sind die ⚠-Markierungen in **Race** und **Championships** die eigentliche Antwort, und eine zweite Unterschrift in derselben Periode gilt als ungeprüft.

## Deine eigenen Custom-AI-Dateien

Der Mod schreibt seine Startfelder in den spieleigenen Ordner für KI-Fahrer, und er überschreibt deine nicht. Für jede Klasse, die er schreibt, wird deine Datei vorher mit einer Sicherung daneben beiseitegelegt, und **Settings** → **Game files** → **Restore originals** stellt sie alle zurück und löscht unsere: *The career mod writes its own AI grids to UserData\CustomAIDrivers, backing up any file you already had… Close AMS2 first; the mod will rewrite its grids next time you play.* Schließ das Spiel, sonst verweigert sich der Knopf – **Close Automobilista 2 first — its files are in use while the game runs.** –, und wenn er läuft, berichtet er, was er getan hat: **Done — {n} of your files restored, {n} mod files removed.**

Klassen, in denen der Mod nie fährt, werden nie angefasst. Bei einer Klasse, in der er fährt, ist deine Datei allerdings nicht die laufende, solange das Startfeld des Mods an Ort und Stelle liegt: Beide können nicht gleichzeitig das Feld sein. Das Wiederherstellen gibt sie dir zurück, und der Mod schreibt sein eigenes beim nächsten Spielen erneut – das hier ist also ein Tausch und keine Zusammenführung.

Schlägt das Beiseitelegen deiner Datei fehl – die Datei ist von etwas gesperrt, ein Rechteproblem, eine volle Festplatte –, schreibt der Mod für diese Klasse gar nichts, statt deine Datei zu riskieren. Du fährst diesen Lauf dann gegen die Fahrer des Spiels statt gegen unsere.

Eine Art von Läufen fährt aus einem anderen Grund mit generischen Fahrern. Strecken mit wenig Abtrieb wie Monza und Le Mans sowie die Ovale setzen die Autos in ein anderes Karosserie-Kit, und AMS2 sucht das Startfeld dann unter einem anderen Klassennamen. Jede uns bekannte Variante ist abgedeckt; ist eine es nicht, sagt der Mod das auf der Strecke und nennt die Klasse im Protokoll, damit sie ergänzt werden kann. [Gegner und Startfelder](DE-Rivals-And-Grids) hat diese Prüfung vollständig.

## Nur Einzelspieler

Alles, was der Mod tut, ist Einzelspieler. Er schreibt dein Rennen in das eigene Custom Race von Automobilista 2, beobachtet es und liest das Ergebnis zurück. Es gibt keinen Koop, keine geteilte Karriere, keine Online-Lobby und nichts im Entwurf, das in diese Richtung zielt.

Nach einer Karrieresitzung online zu gehen ist ein sauberer Schnitt und kein Moduswechsel, und das Spiel sagt das auf dem Vorrennen-Bildschirm: *Racing online next? Close the app and restart the game first.* Das nimmt die Datei des Mods wieder aus deinem Spielordner heraus, und genau so sollte eine Online-Sitzung aussehen.

## REP in der Ecke ist dein Rating

Oben rechts in der App, unter deinem Namen, steht **REP** und eine vierstellige Zahl. Diese Zahl ist dein **Rating**, nicht dein Ruf. Die Beschriftung sitzt an der falschen Stelle. Sie wird korrigiert.

Bis dahin lies diese Ecke als dein Rating. Deine Ruf-Punkte sind die zwei- oder dreistellige Zahl in **Market**, unter **REPUTATION**. Es sind zwei verschiedene Zahlen, die sich aus verschiedenen Gründen bewegen, und [Glossar](DE-Glossary) trennt sie sauber.

## Wenn etwas nicht stimmt

- **„Ich habe AMS2 selbst gestartet und die App hat sich nie verbunden"** – das Spiel liest die Datei des Mods nur beim Start, und die Datei liegt nur in deinem Ordner, solange die App offen ist. Drück **Play** und lass die App das erledigen.
- **„Ich will im VR starten, ohne vorher die App zu öffnen"** – nicht möglich. Die Verbindung entsteht vor dem Start des Spiels, am Monitor wie im VR.
- **„Der randlose Modus kostet mich Bilder und ich will Vollbild"** – es gibt keinen Vollbildmodus. Probier stattdessen **Settings** → **Performance** → **Most cars on track**.
- **„Das Spiel hakt alle paar Sekunden, während die App angehängt ist"** – **View log** unter **Settings** → **Support** nennt, welcher Teil des Mods auf diesen Bildern zu lange braucht. Prüfe im VR außerdem, ob Shared Memory wirklich an ist: Ist es aus, spiegelt das Headset-Panel das ganze Rennen über weiter, statt sich zurückzuziehen.
- **„AMS2 friert nach dem Druck auf Race eine Minute lang ein"** – **Low RAM (experimental)**, unten links auf dem **Play**-Bildschirm. Es gilt ab dem nächsten Start des Spiels.
- **„Meine Bewegungskompensation hört auf zu arbeiten, wenn die App das Spiel startet"** – sie braucht den OpenXR-Modus von AMS2, den nur das Startfenster von Steam anbietet. Setz die Runtime auf **Choose in Steam** und rechne damit, dass das Headset-Panel auf diesem Weg aus bleibt.
- **„Ich habe eine Boxengassenstrafe bekommen und die App tat, als sei nichts gewesen"** – sie liest keine Strafen. Dein sauberes Rennen wird an Kontakten, gestrichenen Runden, schwarzen Flaggen und Schäden gemessen; die Strafe erreicht den Mod nur über die Position, auf der du ins Ziel kommst.
- **„Ich bin vor jemandem ins Ziel gekommen und die App hat uns andersherum"** – der Mod zeichnet die laufende Wertung am Rennende auf, eine nach der Zielflagge hinzugefügte Zeitstrafe steckt also nicht darin.
- **„Ich habe meinen Namen geändert und die Wertung zählt mich doppelt"** – auf der Karte umzubenennen führt sie sofort zusammen; eine Steam-Umbenennung führt sie zusammen, sobald der Mod sie das nächste Mal sieht. Haben beide Namen im selben Lauf gepunktet, überlebt nur das bessere Ergebnis die Zusammenführung.
- **„Ich bin gefahren und eine andere Serie ging auf DNF"** – ihre belegten Tage haben sich überschnitten. Der Dialog **Schedule conflict** sagt das vor dem Start, und **Race anyway** ist der Knopf, der es annimmt.
- **„Die zwei Rennen waren an verschiedenen Tagen und eines wurde trotzdem DNF"** – ein großes Wochenende hält die Tage um sich herum, nicht nur seinen eigenen. Die ⚠-Markierungen in **Race** zeigen, welche Tage ein Lauf tatsächlich belegt.
- **„Das andere Rennen an dem Tag sagt jetzt Elsewhere"** – du bist an diesem Tag schon woanders gefahren. Ein Rennen pro Tag, es sei denn, es ist dieselbe Strecke zu einer Zeit, die sich nicht überschneidet.
- **„Ich habe zwei Verträge unterschrieben, sie kollidieren die ganze Saison, und nichts hat mich gewarnt"** – die Kollisionsmarkierung auf einem Angebot sieht nur auf Saisons, für die du bereits eingeschrieben bist. Eine zweite Unterschrift in derselben Periode bleibt bis zum Jahreswechsel ungeprüft.
- **„Löscht die App meine eigenen KI-Fahrerdateien?"** – nein. Sie werden je Klasse gesichert, und **Settings** → **Game files** → **Restore originals** gibt sie zurück.
- **„Ich habe meine Dateien wiederhergestellt und die Startfelder des Mods kamen zurück"** – sie werden beim nächsten Spielen neu geschrieben. Das Wiederherstellen ist kein Ausschalter.
- **„Gibt es Koop oder Mehrspieler?"** – nein, und es ist auch nichts geplant.
- **„In der Ecke steht REP, aber die Zahl sieht aus wie mein Rating"** – es ist dein Rating. Die Beschriftung ist falsch und wird korrigiert.

## Siehe auch

- [Die Verbindung mit AMS2](DE-Linking-With-AMS2)
- [Erforderliche AMS2-Einstellungen](DE-Required-AMS2-Settings)
- [Voraussetzungen und Kompatibilität](DE-Requirements-And-Compatibility)
- [Im VR spielen](DE-Playing-In-VR)
- [Fehlersuche im VR](DE-VR-Troubleshooting)
- [Gegner und Startfelder](DE-Rivals-And-Grids)
- [Die Uhr und der Kalender](DE-The-Clock-And-The-Calendar)
- [Special Events](DE-Special-Events)
- [Glossar](DE-Glossary)
- [Fehlersuche](DE-Troubleshooting)
- [Einen Fehler melden](DE-Reporting-A-Bug)

---

[English](Known-Limitations) · [Español](ES-Known-Limitations) · [Português](PT-Known-Limitations) · [Italiano](IT-Known-Limitations) · **Deutsch** · [Français](FR-Known-Limitations) · [Русский](RU-Known-Limitations) · [한국어](KO-Known-Limitations)

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
