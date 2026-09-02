# Installation

Zero to Apex installiert sich wie jedes andere Windows-Programm, und wenn du es zum ersten Mal öffnest, findet ein fünfstufiger Assistent dein Spiel, prüft eine Spieleinstellung und bereitet sein Bildmaterial vor.

## Vor dem Download

Starte Automobilista 2 einmal und lass es bis in die Menüs laufen. Schritt 2 des Assistenten sucht den Benutzerordner des Spiels über die Anzeigekonfigurationsdatei, die das Spiel bei seinem ersten Start schreibt – auf einem Rechner, auf dem das Spiel nie gestartet wurde, gibt es dort also nichts zu finden.

Prüfe außerdem deinen freien Speicherplatz. Schritt 4 erzeugt die Fahrzeugfotos und Streckenkarten aus deiner eigenen Kopie des Spiels: Während der Arbeit braucht er rund 10 GB temporären Platz und behält am Ende rund 450 MB. Der temporäre Platz muss auf dem Laufwerk frei sein, auf dem Windows seine temporären Dateien ablegt, und das ist meistens dein Windows-Laufwerk, selbst wenn das Spiel woanders liegt.

## Das Installationsprogramm besorgen

Nimm das Installationsprogramm von der offiziellen GitHub-Release-Seite und von nirgendwo sonst. Zu jeder Veröffentlichung wird neben dem Installationsprogramm eine `SHA256SUMS.txt` hochgeladen, damit du die Datei prüfen kannst, bevor du sie ausführst. In PowerShell gibt `Get-FileHash <das Installationsprogramm> -Algorithm SHA256` den Hash dessen aus, was du hast; stimmt er mit dem veröffentlichten überein, hast du die veröffentlichten Bytes heruntergeladen. Mehr beweist ein Hash nicht. Er beweist für sich genommen nicht, dass irgendeine Datei sicher ist.

Führe es aus und öffne dann **Zero to Apex** aus dem Startmenü.

## Windows-Warnungen und Virenscanner

Der Download ist signiert. Eine Zertifizierungsstelle hat die Identität dahinter geprüft, deshalb nennt die Installationsabfrage einen Herausgeber, statt „unbekannt" zu sagen. Genannt wird der bürgerliche Name des Entwicklers, nicht die Marke – so ein Zertifikat wird auf eine Person ausgestellt, „Zero to Apex" ist dort also nicht der Name, den du liest.

Trotzdem kann dir bei den ersten Downloads einer neuen Version der blaue Bildschirm **Der Computer wurde durch Windows geschützt** begegnen. Dieser Bildschirm zählt, wie viele Menschen genau diese Datei bereits ausgeführt haben, nicht was darin steckt, und kein Zertifikat welcher Art auch immer überspringt ihn. Klicke auf **Weitere Informationen** und dann auf **Trotzdem ausführen**.

Manche Scanner gehen weiter und greifen die Dateien selbst an. Zwei Eigenschaften der App laden dazu ein. Ihre Dateien sind bei jeder Veröffentlichung brandneu und fast niemand hat sie bisher ausgeführt, und das allein genügt einer Engine, die nach Reputation bewertet. Und um ins Spiel zu kommen, legt sie vor dem Start eine Datei namens `dinput8.dll` in deinen Automobilista-2-Ordner, also schreibt hier ein Mod-Ordner in einen Spielordner. Keines von beidem ist ein Urteil über den Inhalt. Urteile ändern sich auch von selbst, ohne dass jemand den Code anfasst, sodass eine Version, die sauber zurückkam, einen Monat später von einer Engine markiert werden kann und von keiner anderen. Wenn deiner sich beschwert, schick uns den exakten Wortlaut und den Namen der Engine, die das gesagt hat.

Wird etwas blockiert oder verschwindet es, arbeite es in dieser Reihenfolge ab:

1. Öffne den **Schutzverlauf** in Windows-Sicherheit und lies, was weggenommen wurde und wie es genannt wurde.
2. Prüfe den SHA-256 des Installationsprogramms gegen die Liste, die mit dieser Veröffentlichung erschienen ist.
3. Stimmt er nicht, lösche die Datei und lade sie erneut von der offiziellen Release-Seite.
4. Stimmt er und du hältst die Blockade für falsch, melde sie deinem Antivirenhersteller als Fehlalarm. Das ist es, was das Problem für alle behebt, nicht nur für dich.

Hol alles, was schon in Quarantäne sitzt, zurück, bevor du die App startest. Eine Datei, die unter Quarantäne stand und danach nur teilweise wiederhergestellt wurde, ist die übliche Ursache für den Fehler über das beschädigte Entpackwerkzeug in Schritt 4.

Wenn du dich nach all dem für eine Ausnahme entscheidest, decken drei Ordner die Dateien ab, die die App schreibt: der Ordner, in den du sie installiert hast, `%LOCALAPPDATA%\ZeroToApex`, wo deine Karriere, deine Einstellungen und deine Protokolle liegen, und dein Automobilista-2-Spielordner, wo der Lader während des Spielens sitzt, dazu die KI-Startfelder, die der Mod schreibt, und alle Skins, die du über die App installierst. Nimm diese Ordner aus, nicht ein ganzes Laufwerk, und niemals anstelle einer vorherigen Hash-Prüfung.

## Die fünf Schritte

Die Kopfzeile zählt sie mit, **Step 1 of 5** bis **Step 5 of 5**, mit Punkten daneben. **Continue** unten rechts bleibt ausgegraut, bis der Schritt erledigt ist, auf dem du stehst, und **Back** bringt dich zum vorherigen.

**1. Language.** English oder Español. Die ganze App wechselt in dem Moment, in dem du drückst, den Assistenten eingeschlossen. Später schaltest du sie mit dem Knopf **EN** / **ES** in der oberen Leiste um, nicht über **Settings**.

**2. Finding Automobilista 2.** Zwei Zeilen, **Game installation** und **Game user folder**. Jede zeigt links den gefundenen Pfad und rechts einen Status-Chip; ein grünes **Found** in beiden heißt, du bist hier fertig. Die Erkennung sucht nur Steam selbst, und zwar an dessen zwei Standardorten unter Program Files auf deinem Laufwerk C:; das Spiel darf danach auf jedem Laufwerk liegen, weil die App von dort deiner Steam-Bibliotheksliste folgt. Ein Steam-Client an einem ungewöhnlichen Ort ist das, was die Suche leer zurückkommen lässt. Steht in einer Zeile **Not found**, drücke **Choose folder…** und zeige selbst darauf. Der Assistent prüft, was du ausgewählt hast, und sagt dir, wenn es der falsche Ordner ist: **Couldn't find AMS2AVX.exe there.** bei der Installation und **Couldn't find graphicsconfigdx11.xml there. Run the game once, then retry.** beim Benutzerordner, was die Meldung ist, die du bekommst, wenn das Spiel nie gestartet wurde. **Continue** bleibt aus, bis beide Zeilen grün sind.

**3. Display requirement.** Hier erklärt sich die App selbst: **The app covers the game window in management mode, so AMS2 must run in borderless.** Wenn du schon richtig eingestellt bist, bekommst du **Borderless is enabled.** und kannst weitergehen. Sonst bekommst du **AMS2 is not in borderless mode.** und zwei Knöpfe. **Fix it for me** ändert die Einstellung für dich und legt vorher eine Kopie deiner ursprünglichen Anzeigekonfiguration an. **Re-check** liest die Einstellung erneut, und das ist der Knopf, den du drückst, nachdem du sie im Spiel selbst geändert hast. Das Spiel muss geschlossen sein, damit die App diese Datei anfassen darf, und solange es offen ist, bekommst du **Close AMS2 first so I can edit the display config.** und der Reparaturknopf ist gesperrt. **Continue** leuchtet erst auf, wenn die App den randlosen Modus liest, und an diesem Schritt führt kein Weg vorbei.

**4. Prepare game assets.** Drücke **Generate now**, und es läuft los, mit einem Fortschrittsbalken und einer Zeile, die benennt, was gerade entpackt und umgewandelt wird, darunter ein Knopf **Cancel**. Es dauert ungefähr drei bis sechs Minuten. Die Bilder entstehen aus deiner eigenen Installation; nichts aus dem Spiel wird weiterverbreitet. Du kannst den Schritt komplett überspringen, indem du **Continue** drückst – dann läuft die App mit Platzhalterbildern, und die echten erzeugst du später über **Settings**, unter **Game assets**, mit **Regenerate**; dieser Reiter erscheint erst, wenn die App mit dem Spiel verbunden ist. Was du nicht kannst, ist weitergehen, während der Schritt läuft.

**5. Your career.** Drei Karten, und die Karte ist der Knopf: In diesem Schritt gibt es kein **Continue**. Arbeit macht hier nur **Import existing save**. Es öffnet eine Ordnerauswahl, damit du eine Karriere aus einer älteren Version herüberholen kannst: Wähle den Ordner, in dem die `career.sav` liegt, nicht den darüber, und die App kopiert diese Datei in ihren eigenen Ordner unter `%LOCALAPPDATA%\ZeroToApex`. Enthält der gewählte Ordner keinen Speicherstand, sagt der Assistent das auf der Stelle – wobei er heute einen kurzen Code ausgibt und keinen Satz. Stammt der Speicherstand aus einer Version, die die Engine nicht mehr lesen kann, erfährst du das erst später, beim Versuch, ihn zu laden. **New career** und **Just explore** schließen beide einfach den Assistenten und lassen dich auf demselben Bildschirm stehen, auf dem die Karriere selbst dann angelegt wird.

Alles, was du ausgewählt hast, wird nach `%LOCALAPPDATA%\ZeroToApex` geschrieben. Der Assistent läuft nicht noch einmal, es sei denn, diese Konfiguration verschwindet, kommt unlesbar zurück oder enthält keinen Pfad zu deinem Spiel mehr.

## Wenn Schritt 4 fehlschlägt

Fehler erscheinen in Rot unter dem Schritt, und die App ersetzt den rohen technischen Auswurf durch etwas, mit dem du etwas anfangen kannst. Drei davon erkennt sie namentlich.

| Was dort steht | Was zu tun ist |
|---|---|
| **The extraction tool needs the .NET Runtime for 64-bit Windows, and it is not installed on this PC.** | Installiere die .NET-Runtime und achte darauf, die x64-Fassung zu nehmen. Die Meldung verlinkt die Download-Seite. |
| **Not enough temporary disk space (~10 GB needed during generation).** | Schaffe Platz auf dem Laufwerk, das Windows für temporäre Dateien nutzt, und das ist nicht zwangsläufig das, auf dem du installiert hast. |
| Eine Meldung, dass das mit der App ausgelieferte Entpackwerkzeug beschädigt ist und nicht starten kann | Eine abgebrochene Installation oder ein Virenscanner, der einen Teil davon in Quarantäne genommen hat. Die Meldung endet mit dem, was zu tun ist: **Reinstall the app — and if your antivirus flags it, allow the install folder — then try again.** |

Alles andere erscheint als **Generation failed:**, gefolgt vom zugrunde liegenden Grund. Kopiere diese rote Zeile, bevor du den Schritt verlässt: Der Assistent zeigt sie, legt sie aber nirgends ab. Derselbe Lauf, später aus **Settings** gestartet, meldet ihn stattdessen als **Failed:**, und der wird im **Activity log** festgehalten – **Settings**, **Support**, **View log** öffnet den Ordner mit den Dateien, die du an einen Fehlerbericht hängst.

**Retry** lässt den ganzen Schritt noch einmal laufen. Es ist unbedenklich, ihn mehrfach zu starten: Bereits vorhandene Bilder bleiben erhalten, und es werden nur die fehlenden erzeugt. Die temporären Dateien werden bei jedem Beenden aufgeräumt, auch beim Abbrechen.

## Was du danach siehst

Am Ende des Assistenten landest du nicht in einer Karriere. Er lässt dich auf dem Startbildschirm stehen, auf dem **Not connected to the game** steht und keine Reiter zu sehen sind, weil in der Karriere nichts funktioniert, solange die App und Automobilista 2 nicht verbunden sind.

Deine Karrieren liegen hier, unter **Driver profile**, in drei Plätzen. Ein leerer Platz zeigt **+ NEW CAREER**; drückst du darauf, wird aus dem Platz **Career pace**, und die Auswahl von **Easy**, **Normal** oder **Hard** legt die Karriere an. Diese Wahl steht für diesen Speicherstand fest: Sie skaliert das Geld, die REP und die XP, die du verdienst, und rührt die KI auf der Strecke nicht an. Solange kein Platz ausgewählt ist, ist **Play** ausgegraut, und die Zeile darunter lautet **Pick a career, or create one, to start**.

Sobald du verbunden bist und die App ihre Reiter zeigt, sieh oben rechts in die Ecke. Dort steht dein Name und darunter die Beschriftung **REP**, gefolgt von einer vierstelligen Zahl. **Diese Zahl ist dein Rating, nicht deine Reputationspunkte.** Die Beschriftung sitzt an der falschen Stelle und wird korrigiert; bis dahin liest du diese Ecke als dein Rating. Deine Reputationspunkte sind die deutlich kleinere Zahl in **Market**, unter **REPUTATION**.

## Wenn etwas seltsam aussieht

- **„Der Assistent kam zurück, obwohl ich schon alles eingerichtet hatte"** – die App überspringt ihn nur, wenn sich ihre Konfigurationsdatei sauber lesen lässt, also schickt dich ein fehlendes oder beschädigtes `%LOCALAPPDATA%\ZeroToApex` noch einmal durch die Runde. Dein Speicherstand ist eine eigene Datei und geht dabei nicht verloren.
- **„Schritt 2 findet mein Spiel nicht, und ich besitze es definitiv"** – die Erkennung durchsucht nur die zwei Standardorte von Steam. Nimm **Choose folder…** und zeige auf den Ordner, in dem das Spiel liegt.
- **„Die Zeile mit dem Benutzerordner bleibt rot"** – diese Zeile sucht eine Datei, die das Spiel bei seinem ersten Start schreibt. Starte Automobilista 2, geh bis in die Menüs, schließe es und drücke dann erneut **Choose folder…**.
- **„Fix it for me tut nichts"** – der Knopf ist gesperrt, solange das Spiel läuft, mit **Close AMS2 first so I can edit the display config.** darunter. Schließe das Spiel und drücke **Re-check**.
- **„Beim Import kam ein kurzer Code statt eines Satzes"** – das heißt, im gewählten Ordner liegt keine `career.sav`. Wähle den Ordner, der die Datei enthält, nicht den darüber.
- **„Die Erzeugung des Bildmaterials brach gleich zu Beginn ab"** – lies die rote Zeile, statt blind zu wiederholen. Fehlende Runtime, kein temporärer Platz und ein beschädigtes Entpackwerkzeug sagen jeweils genau das, und jedes braucht eine andere Lösung.
- **„Alles installiert, aber jedes Auto sieht gleich aus"** – du hast Schritt 4 übersprungen oder abgebrochen und bist damit auf Platzhaltern. **Settings**, **Game assets**, **Regenerate**.
- **„Mein Virenscanner hat während der Installation etwas gelöscht"** – hol es zuerst aus der Quarantäne zurück und prüfe dann den SHA-256 des Installationsprogramms gegen die Liste der Veröffentlichung, bevor du erneut installierst.
- **„Mein Scanner nennt es einen Virus. Ist das sicher?"** – prüfe zuerst den Hash gegen `SHA256SUMS.txt`: Das sagt dir, dass niemand die Datei auf dem Weg zu dir ausgetauscht hat. Melde die Erkennung dann deinem Hersteller als Fehlalarm und schick uns den Wortlaut und den Namen der Engine. Erst danach lohnt sich eine Ausnahme, und nur für die drei oben genannten Ordner.

## Siehe auch

- [Voraussetzungen und Kompatibilität](DE-Requirements-And-Compatibility)
- [Die Verbindung mit AMS2](DE-Linking-With-AMS2)
- [Erforderliche AMS2-Einstellungen](DE-Required-AMS2-Settings)
- [Deinen Fahrer anlegen](DE-Creating-Your-Driver)
- [Wo dein Speicherstand liegt](DE-Where-Your-Save-Lives)
- [Aktualisieren und deinstallieren](DE-Updating-And-Uninstalling)
- [Settings](DE-Settings)
- [Fehlersuche](DE-Troubleshooting)
- [Einen Fehler melden](DE-Reporting-A-Bug)
- [Glossar](DE-Glossary)

---

[English](Installing) · [Español](ES-Installing) · [Português](PT-Installing) · [Italiano](IT-Installing) · **Deutsch** · [Français](FR-Installing) · [Русский](RU-Installing) · [한국어](KO-Installing)

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
