# Fehlersuche

Die Probleme, die tatsächlich gemeldet werden, was hinter jedem steckt und was dagegen hilft. Wo eine andere Seite ein Thema vollständig behandelt, wird es hier benannt und du wirst dorthin geschickt.

## Fang mit dem Protokoll an

**Settings** → **Support** → **View log** (Einstellungen → Support → Protokoll ansehen) öffnet `%LOCALAPPDATA%\ZeroToApex\logs`. Dort liegen zwei Dateien, `zta_support.log` und `zta_engine.log`, und eine Meldung braucht beide.

Alles steht darin: jeder Startversuch, jeder beim Hochfahren gefundene oder fehlende Ordner, jedes abgerechnete Rennen, jeder Kauf, jede Änderung der Schwierigkeit und jeder Befehl, den die App geschickt hat und den das Spiel abgelehnt hat, mitsamt ausgeschriebener Begründung. Eine Zeile geht hinein, wenn du das Kalibrierungsrennen öffnest, den Kartenshop, das Vorrennen einer Veranstaltung, die Fahrererstellung, eine Verhandlung, deine Ergebnisse oder den Jahreswechsel – so lässt sich ein Fehler im Ablauf verorten. Fehler innerhalb der App kommen ebenfalls hinein, bis zu dreißig pro Sitzung, danach schreibt das Protokoll, dass es die Aufzeichnung eingestellt hat. Ein Foto, das nicht lädt, hinterlässt den genauen Pfad, der fehlgeschlagen ist.

Lies es, bevor du irgendetwas schreibst. Mehrere Fehler nennen dort ihre eigene Lösung, in klaren Worten: welches Lackierungspaket dein Startfeld weggeworfen hat, welches Programm auf dem Renderer des Spiels sitzt, welche Renneinstellungen nicht angekommen sind. Die Hälfte dieser Seite endet mit „lies das Protokoll", weil das Protokoll Ursachen kennt, die der Bildschirm nicht zeigen kann. [Einen Fehler melden](DE-Reporting-A-Bug) behandelt, was du sonst noch mitschicken solltest.

Merk dir den Ordnerpfad. Er ist an den Tagen der entscheidende, an denen die App gar nicht weit genug kommt, um **Settings** zu erreichen.

## Die App selbst

**Something went wrong** – *The app hit an unexpected error. It has been recorded in the support log (Settings, Support section). Restarting usually fixes it.* – mit einem Knopf **Restart the app**. Das ist ein einzelner Bildschirm, der sich nicht zeichnen ließ, abgefangen, damit die App nicht stattdessen weiß und stumm wird. Bei einem sehr frühen Fehler erscheint der Text auf Englisch, selbst wenn die App auf Spanisch steht.

Eine App, die sich **ohne jedes Fehlerfenster** schließt, immer an derselben Stelle, ist etwas anderes, und gemeldet wird das bei der Fahrererstellung. Dieser Fall ist nicht gelöst. Gelöst ist das Schweigen: Wenn die native Seite der App stirbt, schreibt sie die vollständigen technischen Angaben in `app_panic.log` im Protokollordner und hinterlässt auf dem Weg nach unten einen Verweis im Support-Protokoll. Wenn das auf dich zutrifft: Lass den aktuellen Build einmal laufen, lass ihn sich schließen, und schick diese Datei. Sie ist die ganze Untersuchung.

Das Fenster öffnet dort wieder, wo du es verlassen hast, auf dem Monitor, auf dem du es verlassen hast, in der Größe, in der du es verlassen hast – und weicht auf einen angeschlossenen Monitor aus, wenn dieser fehlt. Eine App, die „nicht aufgegangen ist", ist also gelegentlich eine App, die auf einem Bildschirm aufgegangen ist, auf den du nicht geschaut hast.

## Ins Spiel kommen

Die Verbindung entsteht durch **Play** und durch nichts sonst. [Die Verbindung mit AMS2](DE-Linking-With-AMS2) hat die vollständige Abfolge. Das hier sind die fünf Arten, auf die es schiefgeht.

**AMS2 didn't start in time.** Die App wartet rund zwei Minuten darauf, dass das Spiel erscheint. Ein Virenscanner ist hier nicht die Ursache – der gibt dir ein anderes Fenster, siehe unten. Ursachen sind: Steam aktualisiert gerade, ein Shader-Neuaufbau nach einem AMS2-Patch, eine kalte langsame Festplatte, oder das Startfenster von Steam steht offen und wartet auf eine Antwort. Und die Meldung ist auch nicht das Ende des Versuchs: Die App hört weiter zu, also lass sie in Ruhe, wenn das Spiel noch lädt – sie öffnet sich von selbst, sobald das Spiel antwortet.

**Es bleibt auf Connecting… stehen oder meldet, dass keine Verbindung besteht.** Die Verbindung ist ein Gespräch, und das kann langsam sein, abgelehnt werden oder schon vergeben sein. Langsam ist der häufige Fall. **AMS2 is running but not linked to the app. Press Link to attach.** erscheint nach einer Handvoll Sekunden ohne Antwort, und Automobilista 2 braucht weit länger, um sein Hauptmenü zu erreichen – diese Meldung über den Ladebildschirmen des Spiels heißt also gar nichts. Im VR kann die Engine noch einmal rund fünfzehn Sekunden länger brauchen. Lass es laufen: Die App kommt in dem Moment nach vorn, in dem das Spiel antwortet, und sie verbindet sich von selbst neu, wenn die Verbindung später abreißt. Nimm es erst ernst, wenn AMS2 schon eine Weile in seinem eigenen Hauptmenü steht.

Beim Abgelehnt-Fall lohnt sich eine Ursache: Nur eine Kopie des Spiels kann die Verbindung halten. Ein zweites, bereits mit dem Mod laufendes Automobilista 2 belegt sie, und das neue hat niemanden zum Reden. Schließ jede Kopie und drücke einmal **Play**. Die App neu zu öffnen oder neu zu laden ist dagegen unbedenklich – die frische Verbindung ersetzt die alte, statt sich dahinter anzustellen – und jede Verbindung wird beim Aufbau ins Support-Protokoll geschrieben.

**AMS2 bridge could not start.** Sicherheitssoftware hat sich die Dateien des Mods geholt. Das Fenster nennt drei Schritte in dieser Reihenfolge: **Open Windows Security > Virus & threat protection > Protection history and check whether Zero to Apex was quarantined.**, **Reinstall only from the official GitHub release, then verify the release SHA-256.** und **If it was blocked, submit the file to your security provider as a false positive.** Die Zeile darüber nennt, was gefehlt hat – **The required Zero to Apex DLL is missing.**, **The Zero to Apex DLL is invalid or damaged.**, **Windows denied access while the AMS2 bridge was starting.** und ein Dutzend weitere. Kopier diese Zeile in deine Meldung; sie ist der Unterschied zwischen einer gelöschten Datei und einem Rechteproblem. Der nächste Abschnitt behandelt die Ausnahmen.

**AMS2 version not supported.** Dein Spiel wurde aktualisiert und der Mod ist noch nicht nachgezogen. **Check for a mod update** ist normalerweise die Antwort. **Continue anyway (at your own risk)** spielt trotzdem, und wenn der Mod sich an diesen Build nicht hängen kann, landest du in der App mit **Safe mode: this AMS2 build is not supported; game actions are disabled.**

**Mit drei Bildschirmen verbindet sich nichts.** Triple-Screen-Systeme werden unterstützt. Wenn der Mod durch die Menüs des Spiels läuft, misst er das Band, in dem das Spiel sein Menü tatsächlich zeichnet, sodass schwarze Ränder und ungewöhnliche Seitenverhältnisse abgedeckt sind, und er merkt sich das Gemessene fürs nächste Mal. Was Triple-Screen-Systeme aufhält, ist die Einstellung dahinter: Sie stehen meist in einem Vollbildmodus, und der Schritt **Display requirement** im Assistenten wird erst grün, wenn er randlos liest. **Fix it for me** setzt das bei geschlossenem Spiel und legt vorher eine Kopie deiner Anzeigekonfiguration an. Siehe [Erforderliche AMS2-Einstellungen](DE-Required-AMS2-Settings).

## Virenscanner: Ist das sicher, und was schließe ich aus?

Zwei Eigenschaften dieser App laden zu einer Erkennung ein, und keine davon ist ein Urteil über ihren Inhalt. Ihre Dateien sind bei jeder Veröffentlichung brandneu und fast niemand hat sie bisher ausgeführt, was für einen Scanner, der nach Reputation bewertet, schon allein reicht. Und um ins Spiel zu kommen, legt sie vor dem Start eine Datei namens `dinput8.dll` in deinen Automobilista-2-Ordner – ein Mod-Ordner, der in einen Spielordner schreibt, also genau das Muster, auf das ein Scanner ausgelegt ist. Außerdem verschieben sich Urteile, ohne dass jemand den Code angefasst hat: Eine Version, die sauber durchkam, kann einen Monat später von einer Engine markiert werden und von keiner anderen.

Prüfen, bevor du ausschließt. Lies **Protection History** in der Windows-Sicherheit, um zu sehen, was geholt wurde und wie es hieß, und vergleiche dann die SHA-256-Prüfsumme des Installationsprogramms mit der Liste, die zu dieser Veröffentlichung erschienen ist. Stimmt die Prüfsumme nicht, lösch die Datei und lade sie erneut von der offiziellen Release-Seite – das ist die Prüfung, die dir sagt, dass niemand die Datei auf dem Weg zu dir ausgetauscht hat. Stimmt sie, meld die Erkennung deinem Anbieter als Fehlalarm und schick uns den genauen Wortlaut und den Namen der Engine.

Erst dann lohnt sich eine Ausnahme, und drei Ordner decken alles ab, was die App anfasst:

| Ordner | Was darin liegt |
|---|---|
| Der Ordner, in den du die App installiert hast | Die App und die Dateien, die sie mitbringt |
| `%LOCALAPPDATA%\ZeroToApex` | Deine Karrieren, Einstellungen, erzeugten Bilder und Protokolle |
| Dein Automobilista-2-Ordner | Die eine zusätzliche Datei, die dort liegt, während du spielst, und die KI-Startfelder |

Schließ diese Ordner aus, nicht ein ganzes Laufwerk. Stell alles wieder her, was schon in der Quarantäne liegt, bevor du startest, denn eine Datei, die in Quarantäne war und dann nur teilweise zurückgestellt wurde, ist die übliche Ursache für den Fehler mit dem beschädigten Extraktionswerkzeug weiter unten. [Installation](DE-Installing) hat den Rest.

## Der Bilder-Schritt beim ersten Start

**Generation failed:** mit einem Grund dahinter. Drei dieser Gründe sind benannt, und jeder braucht seine eigene Lösung.

| Was dasteht | Was zu tun ist |
|---|---|
| **The extraction tool needs the .NET Runtime for 64-bit Windows** | Installiere die .NET-Runtime, und zwar den x64-Build, dann **Retry**. |
| **Not enough temporary disk space (~10 GB needed during generation).** | Schaff Platz auf dem Laufwerk, auf dem Windows temporäre Dateien ablegt – meist dein Windows-Laufwerk, nicht das mit dem Spiel. |
| **The extraction tool that ships with the app (PCarsTools.exe) is damaged, so it cannot start.** | Neu installieren und den Installationsordner im Virenscanner freigeben. Eine abgebrochene Installation oder eine Datei in Quarantäne führt dazu. |

Nichts davon ist fatal. Du kannst den Schritt überspringen und mit Platzhalterfotos spielen, und **Settings** → **Game assets** → **Regenerate** erledigt es später. Es behält, was schon da ist, und erzeugt nur, was fehlt – ein zweiter Anlauf dauert also keine weiteren drei bis sechs Minuten.

## Während das Rennen aufgebaut wird

Ein Druck auf **Race** oder **Rent** übergibt das Spiel für ein paar Sekunden an den Mod. **Hands off for a few seconds** sagt, warum: *We're about to walk through Automobilista 2's menus and write your race into Custom Race. The game can't tell our clicks from yours while that happens, so give us a few seconds.* Der Mod läuft also gleich durch die Menüs des Spiels und schreibt dein Rennen ins Custom Race, und das Spiel kann dabei seine Klicks nicht von deinen unterscheiden. Der Hinweis bittet außerdem um die zwei Dinge, die einen Aufbau wirklich zerstören: **Don't touch the mouse, keyboard or wheel until you see ALL SET on screen. One click of yours lands in the same menu and undoes what we just wrote.** und **Don't Alt+Tab by hand either. The app steps aside on its own and comes back when the race is over.**

Dieser Hinweis hat einen Countdown und einen **Continue**-Knopf, und er startet das Rennen von selbst, wenn der Countdown abläuft. **Er blockiert nie.** Wenn du also davorsitzt, ist der Start längst hinausgegangen, und was hängt, liegt dahinter im Spiel: Prüfe, ob AMS2 wirklich läuft, und lies die nächsten beiden Absätze. **Don't show this again** schaltet den Hinweis dauerhaft aus, **Settings** → **Pre-race reminder** wieder ein.

**Setting up your race…** ist die Abdeckung, die der Mod im Spiel zeichnet, während er schreibt. Früher konnte sie lange stehen bleiben – ein paar Sekunden auf einer großzügigen Maschine, Minuten auf einer knappen –, weil der Mod den gesamten Speicher des Spiels nach den Behältern durchsuchte, in denen deine Einstellungen liegen, und zwar auf genau dem Thread, den das Spiel zum Zeichnen braucht. Darunter lief alles weiter: Die Einstellungen wurden angewendet und das Rennen startete, du konntest es nur nicht sehen. Diese Suche gibt es nicht mehr; der Mod nimmt diese Behälter vom Spiel entgegen, während er jedes Rennen aufbaut. Auf einem älteren Build ist **Low RAM (experimental)** unten auf dem **Play**-Bildschirm dasselbe Mittel und gilt ab dem nächsten Start: *Turn ON if AMS2 freezes for a long time (and its RAM shoots up) when you hit Race.*

Wenn die Abdeckung sich hebt, sagt dir die Plakette darüber, wie es gelaufen ist. Lies sie, statt sie nur zu streifen.

| Plakette | Was sie bedeutet |
|---|---|
| **ALL SET** | *Your race is configured. Some of it will not show here until the race loads, so do not worry if something looks wrong: leave it and hit Start.* Nimm das wörtlich. Mehrere Werte erscheinen erst auf dem Custom-Race-Bildschirm, wenn das Rennen lädt, und sie von Hand zu „korrigieren" ist der Weg, aus einem guten Rennen ein schlechtes zu machen. |
| **CHECK THE SETUP** | *We could not apply everything. Check this before hitting Start:*, gefolgt von den Gruppen, die nicht angekommen sind – **RACE**, **RIVALS**, **AI DIFFICULTY**, **WEATHER**, **START TIME**, **START**, **PIT RULES**, **PRACTICE / QUALI**, **CAR**, **TRACK**. Stehen **CAR** oder **TRACK** in dieser Zeile, ist das Rennen nicht das, was dein Kalender sagt, und bei diesem lohnt es sich, zurückzugehen. |
| **SHARED MEMORY OFF** | *This race will NOT be scored: the mod cannot see it start or finish.* Diese schlägt die beiden anderen, weil sie als einzige das ganze Rennen sinnlos macht. Die Lösung kommt mit: *AMS2 > Options > System > Shared Memory = "Project CARS 2", then restart the game*. |

Drei Dinge sorgen dafür, dass Einstellungen nur halb ankommen, und alle drei fühlen sich an wie ein Mod, der sich danebenbenimmt.

**Ein aktives Preset in deinem Spiel.** Ein Preset filtert die Streckenliste und schreibt seine eigenen Regeln in denselben Custom-Race-Bildschirm, in den der Mod schreibt. Ist eines an, ist die Ortsliste kurz und unter dem Streckenfoto sitzen zwei zusätzliche Knöpfe. Schalte den Preset-Filter aus, bevor du aus der App heraus startest. Das ist das Erste, was du prüfen solltest, wenn ein Rennen mit einer Regel oder einer Strecke hochkommt, die du nicht gewählt hast, und es verstärkt sich mit jedem Feld, das unter **Settings** → **Race setup** auf **Inherited** steht, denn das lässt bewusst stehen, worauf Custom Race zuletzt gesetzt war – Preset-Reste eingeschlossen.

**Von Hand im Spiel etwas ändern zwischen zwei Starts.** Hast du selbst ein anderes Auto oder eine andere Strecke gewählt oder den Gegnereditor geöffnet, konnte der nächste automatische Aufbau früher an eine Stelle schreiben, die das Spiel nie liest: alle Prüfungen grün, auf dem Bildschirm weiterhin deine manuelle Auswahl, und geladen wurde die falsche Kombination. Der Mod merkt jetzt, dass eine manuelle Änderung stattgefunden hat, und nimmt statt der Abkürzung den langen Weg. Aus dem Rennbildschirm des Spiels herauszugehen und dasselbe Rennen erneut anzuwenden, erzeugte früher ebenfalls ein falsches **CHECK THE SETUP**; auch das ist weg.

**Ein VR-Start mit unsichtbarem Desktop-Fenster.** Der Mod steuert das Desktop-Fenster des Spiels. Minimiert, verdeckt oder nie gezeichnet, kommen die Schreibvorgänge nur halb an. Halte das Spiegelfenster von AMS2 auf dem Bildschirm, während der Aufbau läuft. [Fehlersuche im VR](DE-VR-Troubleshooting) hat den Rest.

Eine Warnung ist gar keine: An einem Multiclass-Wochenende übernimmt das Spiel, wie die Gegner auf die Klassen verteilt werden, deshalb ist es zu erwarten, dass **RIVALS** anders zurückgelesen wird. Das Protokoll sagt das in einer ruhigen Zeile, statt Alarm zu schlagen.

## Ruckler, Einfrieren und Bildraten

Ein blockiertes AMS2-Fenster, während die App dahinter arbeitet, ist die Speichersuche von oben. Das ist der große Fall, und er ist behoben.

Zyklische Mikroruckler *während die App läuft*, die verschwinden, sobald sie es nicht mehr tut, hatten drei getrennte Ursachen, und alle drei sind geschlossen. Die Markttafel wurde jedes Mal von Grund auf neu gebaut, wenn die App ihren Zustand aktualisierte – rund alle anderthalb Sekunden, auf dem Thread des Spiels, ein ganzes Rennen lang –, und das nur, um eine Kennzahl zu zählen. Die automatische Menüführung versuchte weiterhin, den Custom-Race-Bildschirm zu erreichen, als das Rennen längst lief. Und ein Hook, dessen Installation fehlschlug, wurde innerhalb der Renderschleife des Spiels erneut versucht, was deine Bildrate glatt halbieren konnte.

Im VR ist meist das Headset-Panel die Ursache. Bei weggeräumtem Panel wurde die App weiterhin Bild für Bild für niemanden abgegriffen und kopiert; auf Oculus wurde ein Abgriff, der nicht starten konnte, jede Sekunde auf dem Render-Thread des Headsets wiederholt; und eine veraltete Kopie der geteilten Daten des Spiels ließ das Panel ein ganzes Rennen lang ausgeklappt und übermittelte ein Fenster, das niemand sehen konnte. Alle drei sind behoben, und das Panel folgt jetzt der Wahrheit: weg, wenn die Sitzung beginnt, zurück, wenn du ins Menü zurückkehrst.

Ruckeln, das zusammen mit **anderen Sim-Hilfsprogrammen** auftritt, ist ein anderes Problem, und der Weg hinein ist das Protokoll. Alles, was sich um den Renderer des Spiels legt – Aufnahme- und Streaming-Overlays, NVIDIA Smooth Motion, Übersteuerungen der NVIDIA App –, konkurriert mit dem Panel des Mods im Spiel. Findet der Mod so etwas beim Start, schreibt er die Lösung namentlich ins Support-Protokoll, bis hin zum genauen Schalter: *NVIDIA App > Graphics > Automobilista 2 > Smooth Motion OFF, then restart the game*. Dieselbe Umhüllung sorgt auch dafür, dass Ladeabdeckung und Plakette überhaupt nicht erscheinen – ein Rennen, das sich scheinbar ohne Abdeckung und ohne Plakette selbst aufbaut, ist derselbe Befund.

Wenn deine Maschine ein volles Startfeld schlicht nicht bewegen kann, ist das kein Fehler, und es gibt eine Einstellung dafür: **Settings** → **Performance** → **Most cars on track**, mit **No limit**, **32**, **24**, **20** und **16**. *Bigger grids are trimmed to this number. Smaller ones are left alone, and a multiclass weekend shares the limit between its classes.* Größere Startfelder werden also auf diese Zahl gestutzt, kleinere bleiben unangetastet, und ein Multiclass-Wochenende teilt sich das Limit unter seinen Klassen auf. Es gilt ab dem nächsten Start, und die gelbe Zeile nach der Änderung sagt das: **New limit saved. AMS2 reads it when it starts — if the game is open right now, restart it to race with this limit.**

## Das Rennen wurde nicht gezählt

Zwei Regeln erklären die meisten dieser Fälle.

**Ein Rennen wird über Shared Memory gewertet.** Ist es aus, sieht der Mod die Sitzung nie starten und sieht dich nie über die Linie kommen – es gibt also kein Ergebnis, kein Preisgeld, keine XP und keine Meisterschaftspunkte. Gefahren hast du es trotzdem; es existiert nur nicht. Die App sagt das in einem orangen Banner, **Shared Memory disabled in AMS2** – *Without it the mod can't read results or settle your races. Enable it in AMS2: Options → System → Shared Memory = "Project CARS 2", then restart the game.* –, und das Spiel sagt es in der Plakette, bevor du auf Start drückst. Siehe [Erforderliche AMS2-Einstellungen](DE-Required-AMS2-Settings).

**Ergebnisse warten darauf, dass du das Rennen verlässt.** Die Ziellinie zu überqueren öffnet **Results** nicht; die Sitzung zu verlassen tut es. Während du fährst, zeigt die App **Race launched** mit **Waiting for the race to finish…**. Geh zurück ins Hauptmenü von AMS2, und die App kommt mit deinem Ergebnis nach vorn. Zwei Dinge überspringen dieses Warten: ein simuliertes Rennen, das keine Sitzung zum Verlassen hat, und ein Spiel, das nicht mehr antwortet – dort gibt die App ihm ein paar Sekunden und öffnet das Ergebnis dann trotzdem, statt dich zu bitten, ein Rennen zu verlassen, das es nicht mehr gibt.

**Das Rennen, das endet, muss das Rennen sein, das gestartet wurde.** Der Mod vergleicht Strecke und Klasse der endenden Sitzung mit denen, die er geschrieben hat. Hast du eines von beiden nachträglich in den Menüs des Spiels geändert, ist das ein anderes Rennen, und es wird bewusst nicht gewertet – kein Ergebnis, kein verbrauchter Lauf, nichts in deiner Karriere. Das Protokoll nennt beide Seiten der Abweichung, wenn es passiert.

Es gibt außerdem einen selteneren Fehler, den man benennen sollte, weil er die Meldung „passiert mir ab und zu" erzeugt hat: Das Spiel setzt bei einem Sitzungswechsel einen internen Zähler zurück, und der Mod benutzte diesen Zähler, um zu wissen, ob er ein halb geschriebenes Bild erwischt hatte. Landete er auf der falschen Seite dieses Zurücksetzens, wurde jeder einzelne Lesevorgang abgelehnt, still, für den Rest des Rennens – ein gewonnenes Rennen und nichts aufgezeichnet. Das ist behoben.

**Das Kalibrierungsrennen wird immer wieder verlangt.** Seine Sperre löst sich, wenn das Rennen abgerechnet ist, alles oben Gesagte gilt also auch hier. Zusätzlich muss der Führende über die Linie kommen. [Das Kalibrierungsrennen](DE-The-Calibration-Race) hat die Einzelheiten.

**Das Ergebnis kam falsch heraus, nachdem du in die Box zurückgefahren bist.** In die Garage zurückzukehren ist eine Aufgabe: AMS2 markiert dich als ausgeschieden, der Mod schreibt **DNF**, und du bekommst keine Punkte statt der Position, auf der du unterwegs warst. Wenn du früh fertig bist und das Rennen ehrlich abgerechnet haben willst, nimm das spieleigene **Simulate to end**, bevor du die Sitzung verlässt – dafür ist der Ladehinweis *Finished early? Press 'Simulate to end' to settle the race* da. Steigst du aus, während das Rennen noch läuft, rechnet der Mod aus dem Bild ab, das er gerade hielt, und er frischt dieses Bild bis zum Moment deines Ausstiegs auf – geschrieben wird also die letzte Wertung, die er gesehen hat, und nicht der Augenblick, in dem du ausgestiegen bist. Eine verwandte Merkwürdigkeit ist behoben: An der Ziellinie schwenkt AMS2 seine Kamera auf ein anderes Auto, und das Ergebnis konnte von demjenigen abgelesen werden, bei dem die Kamera gelandet war – fremde Position, fremde beste Runde, ein DNF, das nicht deines war. Deine Zeile wird jetzt über deinen eigenen Namen gefunden. [Dein Ergebnis lesen](DE-Reading-Your-Results) behandelt, was die Abrechnung sehen kann und was nicht.

**Du gewinnst alles, ohne zu fahren.** Das ist **Race simulation (debug)**, und es tut genau, was es sagt: *races don't launch in the game; the mod generates the result (mostly podiums, can fail) to test career progression*. Rennen starten also nicht im Spiel, sondern der Mod erzeugt das Ergebnis, um den Karrierefortschritt zu testen. Achte auf **Race simulation: ON** auf dem **Play**-Bildschirm oder auf die Markierung **SIM**; derselbe Schalter steht in **Settings**. Schalte ihn aus, und das nächste Rennen startet wirklich.

## Zahlen, die falsch aussehen

**REP oben rechts in der Ecke ist nicht dein Ruf.** Unter deinem Namen zeigt die App **REP** und eine vierstellige Zahl, und diese Zahl ist dein **Rating**. Die Beschriftung sitzt an der falschen Stelle. Sie wird korrigiert; bis dahin lies die Ecke als dein Rating. Deine Ruf-Punkte sind die zwei- oder dreistellige Zahl in **Market** (dem Fahrermarkt), unter **REPUTATION**. Derselbe Beschriftungsfehler steckt in jedem Angebot: **REPUTATION REQUIRED** ist ein Wert auf der Rating-Skala – vergleich ihn mit der Ecke, nicht mit der **REPUTATION**-Anzeige. [Glossar](DE-Glossary) stellt die beiden Zahlen nebeneinander.

**P0 und 0 Punkte in einer Meisterschaft, in der du eingeschrieben bist.** Keine gelöschte Saison. **MY CHAMPIONSHIPS** zeigt deinen Platz in der Serientabelle, und in dieser Tabelle stehst du erst, wenn ein Lauf der Serie abgerechnet ist – eine Serie, in der du eingeschrieben bist, aber noch nicht gefahren, liest sich also als Null. Sie füllt sich mit deinem ersten abgerechneten Lauf; steht dort nach einem gefahrenen Lauf immer noch Null, wurde dieser Lauf nicht abgerechnet, und der Abschnitt darüber ist die richtige Stelle zum Nachsehen. Jede Tabelle wird zum Jahreswechsel bewusst geleert – die Abschlussplatzierung der letzten Saison ist abgelegt, nicht verloren.

**Berechneter Schaden an einem Auto, das du nie gefahren hast.** Dafür gibt es zwei verschiedene Gründe, und [Geld](DE-Money) trennt sie. Die **Insurance premium** (Versicherungsprämie) beim **Season end** wird für jeden Vertrag berechnet, den du zum Jahreswechsel hältst, auch für einen, der in der Wechselperiode für eine noch nicht begonnene Saison unterschrieben wurde – sie kann also vor dem ersten Lauf dieses Cockpits eintreffen. Schaden aus einem Versuch, den du neu gestartet hast, ist etwas anderes und wird nicht mehr berechnet: Die Reparaturrechnung wird ab einem frischen Ausgangswert gemessen, der bei jedem Start genommen wird, sodass nur das zählende Rennen berechnet wird und ein sauberer letzter Lauf auch als sauber zählt.

**Jedes Rennen ist länger als der Tank.** Das war ein echter Fehler: Der Multiplikator maß gegen einen festen Maßstab statt gegen das Rennen, das du tatsächlich gefahren bist, sodass ein Rennen über vierzehn Runden Sprit für einundzwanzig Runden verlangte. Er folgt jetzt allein deiner Distanzwahl und kann nie mehr als eine Tankfüllung verlangen.

**Das Kalibrierungsrennen hat Sprit für eine Runde.** Gleicher Fehler, gleiche Lösung. Die Kalibrierung ist ein festes kurzes Rennen, das immer über die volle Distanz läuft, es wird also nichts dafür skaliert. Siehst du es trotzdem, setz **Fuel usage** unter **Settings** → **Race setup** → **Auto race multipliers** auf **Off**.

**Reifen nutzen sich nie ab.** Steht **Tyre wear** auf **On**, gilt *full distance stays at x1, shorter ones scale up to x5* – die volle Distanz bleibt bei x1, kürzere werden bis x5 hochskaliert, sodass ein Rennen über die volle Distanz mit echtem Verschleiß läuft und ein kurzes entsprechend angehoben wird. Bleiben die Reifen das ganze Rennen über frisch, steht der Schalter auf **Off** und deine eigene Einstellung in Automobilista 2 ist die, die läuft. So oder so wird deine globale Einstellung nach jedem Rennen zurückgesetzt. [Wetter und Rennformat](DE-Weather-And-Race-Format) hat die Vorschauzeile, die dir beide Achsen vor dem Start nennt.

## Das Startfeld auf der Strecke

Automobilista 2 hängt jeden KI-Fahrer über den Namen der Lackierung an ein Auto. Passt dieser Name zu keiner tatsächlich installierten Lackierung, wirft das Spiel den gesamten Eintrag dieses Autos weg und setzt einen eigenen Fahrer mit Standardfähigkeiten hinein – ohne Fehlermeldung, ohne Warnung, und alles, was du merkst, ist, dass sich die KI seltsam anfühlt und die Namen fremd sind. Der Mod vergleicht jedes Rennen das echte Startfeld mit dem, was er geschrieben hat, und schreibt Ursache und Lösung ins Support-Protokoll, wenn zu wenige der beurteilbaren Autos von uns sind. Bei einem kurzen Startfeld oder einem einzelnen generischen Lückenfüller bleibt er still, denn beides ist normal.

| Symptom | Was dahintersteckt |
|---|---|
| Die Namen im Rennen sind nicht die, die die App zeigt | Das Spiel fährt das Startfeld, das es beim Start gelesen hat. AMS2 liest Startfelder nur beim Start. Das Banner **The grids on track are out of date** bietet **Restart AMS2 now** und erledigt es für dich. |
| Das ganze Feld besteht aus anonymen Fahrern des Spiels | Das Startfeld wurde verworfen. Meist ein Lackierungspaket, das die Lackierungen umbenannt hat, auf die unser Startfeld zeigt. Entferne oder deaktiviere es, oder erzeuge die Startfelder in **Settings** neu, und starte dann das Spiel neu. Das Protokoll listet die Fahrer auf, die es nicht erkannt hat. |
| Nur bestimmte Strecken tun das – Monza, Le Mans, die Ovale | Diese Strecken fahren ein anderes Aero-Kit, und das Spiel sucht das Startfeld dann unter einem anderen Klassennamen. Das ist ein anderer Befund als der obige, und das Protokoll sagt das ausdrücklich, denn dich Skins deinstallieren zu schicken, die nichts damit zu tun hatten, war der alte Fehler. Das Startfeld wird für jede uns bekannte Variante geschrieben; rutscht doch eine durch, druckt das Protokoll den Klassennamen zum Melden. |
| Derselbe Fahrer taucht zweimal auf, mit einer Zahl hinter dem Namen | Eine Klasse, in der die Karriere nie fährt, hat kein Meisterschaftsfeld hinter sich, ihr Startfeld wiederholt also eine kurze Besetzung über die Lackierungen und nummeriert sie durch, damit die Namen eindeutig bleiben. In einer Karriereklasse taucht jede Person genau einmal auf, und die Wertung zählt einen Fahrer pro Lauf einmal – sein bestes Ergebnis –, so oft ein Startfeld ihn auch aufführt. |
| Ein Rivale zeigt eine Kennung statt eines Namens – ein kurzes Kürzel und eine lange Zahl | Ein Fahrer, den die Welt bei einem Jahreswechsel erfunden hat und dessen Name sich nicht aufbauen ließ; er taucht deshalb ab deiner zweiten Saison auf. Meldenswert, mit Saison und Serie. |

[Gegner und Startfelder](DE-Rivals-And-Grids) erklärt, woher jedes Feld kommt und warum die Größe des Startfelds festgelegt ist.

## Knöpfe, die nichts tun

**Der Annehmen-Knopf bei einem Angebot.** Eine Unterschrift läuft durch eine Reihe von Prüfungen, und eine abgelehnte wird auf dem Bildschirm benannt: **You already have a contract with this series for that season**, **Your exclusive contract blocks signing for that season**, **You can't cover this seat's buy-in**, **You need this championship's superlicense first**, **The signing window is closed**, **This offer is no longer available**, **The deal fell through — refresh the market and try again**, **Could not complete the action — refresh and try again**. Die letzten beiden sind die ohne einzelne benannte Ursache: Geh zurück nach **Market** und öffne das Angebot erneut. Siehe [Angebote](DE-Offers) und [Der Market-Bildschirm](DE-Market).

**Einen von mehreren Verträgen kündigen.** Es gibt bewusst keinen einzelnen Knopf, der alle beendet. Jede Vertragskarte trägt ihr eigenes **Terminate contract**, unter **Paddock** → **MY CONTRACTS** (Fahrerlager → Meine Verträge). Fehlt der ganze Reiter, steht in der Kopfzeile **DECISION WEEK**, und er kommt zurück, wenn diese Woche vorbei ist. Siehe [Verträge](DE-Contracts).

**Kalenderläufe, die den Klick verweigern.** Vierzehn Meisterschaften – Formula One, WEC, IMSA GTP, Indycar und die Werks-Startfelder der GT- und Prototypen-Ära – sind geschlossene Felder, in die du nicht aus eigener Kraft kommst, und der Kalender hat sie früher als verfügbar gezeichnet und den Klick dann stumm abgelehnt. Sie sagen jetzt **By invitation**, mitsamt dem Weg hinein: *Closed grid — teams hire from the Market. Sign a contract to race here.* Läufe der Erinnerungsära derselben Klassen waren versehentlich mit in diesem Netz und sind wieder offen, denn bei einer Erinnerung ist die Eintrittskarte das Auto und nicht ein Vertrag. Läufe können außerdem **Requires superlicense**, **Requires DLC** oder **One race per day** tragen.

**Sonderveranstaltungen, in die du nicht kommst.** Eine Veranstaltungskarte ist nur anklickbar, solange sie läuft, spielbar ist und ihre Inhalte installiert sind. Kommende und beendete Karten sind bewusst nicht anklickbar, und die Markierung darauf sagt, welcher Fall vorliegt. **NEEDS {product}** oder **MISSING CONTENT** heißt, dass die Veranstaltung auf einer Strecke oder Klasse läuft, die du nicht besitzt, und sobald du sie besitzt, öffnet sie sich von selbst. Eine Veranstaltung nur für Unterstützer ist anklickbar und führt dich zu Patreon. Eine, die sich nicht aufbauen lässt, gibt dir **Couldn't set this event up**. Siehe [Special Events](DE-Special-Events).

**Open event in einer Einladungsmail, die nichts tat.** Das gab es wirklich. Der Knopf schlug die Veranstaltung in der beim Start geladenen Liste nach, und diese Liste wurde einmal gelesen, während die frische Fassung noch heruntergeladen wurde – verlorst du dieses Rennen, war der Knopf die ganze Sitzung über tot, ohne Fehlermeldung irgendwo. Die Liste wird jetzt in dem Moment neu gelesen, in dem der Download ankommt, und eine Veranstaltung, die sich trotzdem nicht finden lässt, wird mit dem Gesuchten ins Support-Protokoll geschrieben. Beachte außerdem: Eine frisch heruntergeladene Veranstaltung erscheint nicht in einem bereits laufenden AMS2; sie ist nach einem Neustart des Spiels da.

**Ein installiertes Skin-Paket, das nicht INSTALLED anzeigt.** Die Markierung bezieht sich nicht auf die abgelegte Datei, sondern auf die Lackierungen in deinem Spiel: Sie zählt, wie viele Lackierungen des Pakets tatsächlich gefunden werden. Starte zuerst AMS2 neu, denn das Spiel liest Lackierungen nur beim Start, und weder die Markierung noch die echte Vorschau erscheint vorher. Verweigert es sich weiterhin, tragen die Lackierungen in deinem Spiel nicht die Namen, die dieses Paket mitbringt, oder es wurde danach ein zweites Paket für dasselbe Auto installiert – bei zwei Paketen für ein Auto bekommt nur das die Markierung, das zu mehr Lackierungen passt. Ein installiertes 7-Zip betrifft nur das Entpacken des Archivs, und der Fall ohne 7-Zip sagt das ausdrücklich: **Unpacking the file needs 7-Zip, and it was not found on this PC. Install it and drop the pack again.** Siehe [Skins](DE-Skins).

## Namen und Beschriftungen, die falsch aussehen

**Post mit einem internen Streckennamen.** Post nach dem Rennen, **Times** (Zeiten) und das Rennprotokoll druckten früher Ort und Variante aneinandergeklebt – „Silverstone Silverstone_Intl_2019". Sie werden jetzt sauber zusammengesetzt, du bekommst also den lesbaren Namen. Einträge, die bereits in einer alten Karriere stehen, behalten den alten Text.

**Eine Klasse in der falschen Disziplin.** Die Disziplin ist das, was Serien zu Familien gruppiert und sie in **Race** (Rennen) und **Tree** (Baum) einfärbt. Sie wird aus der Serie hergeleitet, wo das funktioniert, und ausdrücklich festgelegt, wo die Herleitung danebenlag; eine Reihe von Serien, die früher in die Einsitzer fielen – Tourenwagen-Cups, Einstiegsleitern, GT-Markenpokale, Prototypen –, ist jetzt ausdrücklich benannt. Kartcross ist Rallycross, die Caterhams sind die Einstiegsleiter, und beides passt überall zusammen. Landet doch noch eine in der falschen Familie, meld den Seriennamen. Siehe [Serien und Epochen](DE-Series-And-Eras).

**Erinnerungen, die dir mehrere Väter geben.** Behoben. **Memories** (Erinnerungen) leitet den Platz jeder Ära in deinem Stammbaum aus dem Geburtsjahr auf deiner Fahrerkarte ab, und zwei Ären, die in dieselbe Generation fielen, wurden beide dein Vater genannt. Nur das jüngste Jahrzehnt einer Generation ist jetzt die direkte Linie – Vater, Großvater, Urgroßvater –, und der Rest dieser Generation sind deine Onkel und Großonkel, sodass sich der Baum als eine Familie liest. Ein anderes Geburtsjahr auf deiner Karte verschiebt den ganzen Baum, und das ist so gewollt und kein Fehler. Siehe [Memories](DE-Memories).

## Lenkräder, Gamepads und Eingaben

**Dein Lenkrad geht im Spiel nicht mehr.** Fang hier an, denn es ist fast immer dasselbe. Der Mod kommt über eine Datei in Automobilista 2 hinein, die die App vor dem Start neben die ausführbare Datei des Spiels legt, und diese Datei heißt `dinput8.dll` – ausgerechnet die Windows-Bibliothek, über die das Spiel Lenkräder und Pedale liest. Unsere reicht jeden Aufruf direkt an die Windows-eigene Kopie weiter, die Eingaben laufen also unangetastet durch; eine veraltete oder beschädigte Fassung dieser Datei ist dagegen ein totes Lenkrad.

Drei Tatsachen machen die Lösung offensichtlich:

- Die App nimmt diese Datei wieder heraus, wenn du sie schließt, Alt+F4 eingeschlossen, und räumt beim nächsten Start einen Rest weg, falls sie abgeschossen statt geschlossen wurde. Windows löscht keine Datei, die das Spiel geöffnet hält – läuft AMS2 also noch, wartet die App auf dessen Ende; überlebt das Spiel diese Wartezeit, erledigt es der nächste Start der App.
- Ein Druck auf **Play** schreibt jedes Mal eine frische Kopie. Ein AMS2-Update, das sie löscht, gefährdet nichts – das nächste **Play** legt sie zurück.
- AMS2 direkt aus Steam zu starten, mit geschlossener App und ohne diese Datei, ist dein schlichtes, unmodifiziertes Spiel. Das ist der Test, ob der Mod überhaupt beteiligt ist.

Also: AMS2 schließen, dann die App einmal öffnen und wieder schließen, dann AMS2 aus Steam starten und das Lenkrad prüfen. Geht es, starte wieder über **Play**. Liegt die Datei bei geschlossener App immer noch im Spielordner, lösch sie von Hand. Und falls du schon eine eigene `dinput8.dll` von einem anderen Mod hattest: Unsere überschreibt sie nie – deine wird unter demselben Namen mit der Endung `.ztobak` beiseitegelegt und zurückgestellt, wenn unsere geht –, aber solange unsere an Ort und Stelle liegt, ist es der andere Mod, der nicht geladen wird. [Aktualisieren und deinstallieren](DE-Updating-And-Uninstalling) listet alles auf, was der Mod in deinen Spielordner schreibt, und wer es jeweils wieder herausnimmt.

**Dein Lenkrad steht nicht in der App.** Das ist etwas völlig anderes, und es ist kein Fehler. **Settings** → **Controller / wheel** zeigt, was die App sehen kann, und ein Gerät gilt als abwesend, bis du es anfasst: **No device detected yet. Press a button on your controller or wheel with this window in front: the browser does not reveal a device until you do.** Drück etwas, während die App im Vordergrund ist, und es erscheint, samt live angezeigtem Knopf oder Achse als **Button** oder **Axis** mit einer Zahl. Belegungen werden je Gerät gespeichert, ein Rig mit Lenkrad, Gamepad und Buttonbox hält also drei getrennte, und **Reset to defaults** setzt nur die zurück, die du gerade ansiehst. Das Steuerkreuz eines Lenkrads kommt als Achse an und wird als solche angenommen. Siehe [Ohne Maus navigieren](DE-Navigating-Without-A-Mouse).

**Noch eine Eingaberegel, für den Aufbau selbst.** Solange **Setting up your race…** auf dem Bildschirm steht, kann das Spiel deine Klicks nicht von denen des Mods unterscheiden, und ein Stupser ans Lenkrad landet im selben Menü. Genau darum bittet **Don't touch the mouse, keyboard or wheel until you see ALL SET on screen.**

## Wenn etwas nicht stimmt

- **„Es sagt AMS2 didn't start in time, dabei hatte ich sogar den Virenscanner aus"** – ein Virenscanner erzeugt das Fenster **AMS2 bridge could not start**, nie eine Zeitüberschreitung. Eine Zeitüberschreitung ist ein langsames Steam, ein Startfenster, das auf eine Antwort wartet, oder ein abgebrochener Start. Lass die App offen; sie verbindet sich, sobald das Spiel endlich antwortet.
- **„Es bleibt ewig auf Connecting… stehen"** – prüfe, ob AMS2 wirklich in seinem Hauptmenü steht und nicht hinter dem Startfenster von Steam, und ob nur eine Kopie des Spiels offen ist. Bei zwei Kopien verbindet sich keine.
- **„Mein Scanner nennt es einen Virus. Ist das sicher, und was schließe ich aus?"** – vergleiche zuerst die SHA-256-Prüfsumme des Installationsprogramms mit der Liste der Veröffentlichung, dann meld die Erkennung deinem Anbieter. Willst du trotzdem eine Ausnahme, sind es drei Ordner: der Installationsordner, `%LOCALAPPDATA%\ZeroToApex` und dein Automobilista-2-Ordner.
- **„Das Spiel war nach dem Druck auf Race minutenlang im Hauptmenü eingefroren"** – die Speichersuche hinter **Setting up your race…**. Sie ist weg. Auf einem älteren Build schalte **Low RAM (experimental)** ein und starte neu.
- **„Ich hänge auf dem Hände-weg-Bildschirm fest"** – dieser Hinweis blockiert nie: Er zählt herunter und startet das Rennen selbst, und **Continue** überspringt ihn. Was hängt, ist der Start dahinter. Prüfe, ob AMS2 läuft, und lies das Support-Protokoll.
- **„Die Plakette sagt CHECK THE SETUP"** – lies die zweite Zeile, die die nicht angekommenen Gruppen nennt. Ein im Spiel aktives Preset, eine manuelle Änderung in dessen Menüs oder ein verdecktes Desktop-Fenster im VR sind die drei üblichen Gründe.
- **„Es gab überhaupt keine Abdeckung und keine Plakette"** – etwas legt sich um den Renderer des Spiels. Das Support-Protokoll nennt es, und bei NVIDIA Smooth Motion nennt es auch den Schalter.
- **„Ich habe gewonnen und nichts wurde aufgezeichnet"** – Shared Memory. Die Plakette vor dem Start hätte **SHARED MEMORY OFF** gezeigt. Setz es in AMS2 und starte das Spiel neu.
- **„Die App wartet immer noch, dabei bin ich längst fertig"** – die Ziellinie zu überqueren heißt nicht, die Sitzung zu verlassen. Geh zurück ins Hauptmenü von AMS2, und die App kommt mit deinem Ergebnis nach vorn.
- **„Ich bin in die Box zurückgefahren und es wurde ein DNF geschrieben"** – in die Garage zurückzukehren ist eine Aufgabe. Nimm **Simulate to end**, wenn du früh fertig sein willst.
- **„Meine Meisterschaft zeigt P0"** – du hast in dieser Serie noch keinen Lauf abgerechnet. Es ist keine verlorene Saison.
- **„REP in der Ecke ist vierstellig und mein Ruf ist es nicht"** – diese Ecke ist dein Rating. Die Beschriftung ist falsch und wird korrigiert.
- **„Ich gewinne ständig, ohne zu fahren"** – **Race simulation (debug)** ist an. Schalte es auf dem **Play**-Bildschirm oder in **Settings** aus.
- **„Die KI benimmt sich seltsam und ich kenne die Namen nicht"** – starte AMS2 zuerst aus der App neu, denn Startfelder werden nur beim Start gelesen. Bleibt es dabei, wurde das Startfeld verworfen, und das Support-Protokoll nennt den Grund.
- **„Ein Meisterschaftslauf öffnet nicht"** – achte auf **By invitation**, **Requires superlicense**, **Requires DLC** oder **One race per day** darauf.
- **„Die App schließt sich ohne Fehlermeldung"** – lass den aktuellen Build einmal laufen, lass ihn sich schließen, und schick `app_panic.log` aus dem Protokollordner mit deiner Meldung.
- **„Mein Lenkrad ist nach einem Update im Spiel gestorben"** – schließ AMS2, öffne und schließ die App einmal, damit sie die Datei aus dem Spielordner räumt, und probier das Spiel dann direkt aus Steam.
- **„Mein Lenkrad steht nicht in Settings"** – drück einen Knopf daran, während das App-Fenster im Vordergrund ist. Vorher erscheint nichts.
- **„Ich will als Nächstes online fahren"** – schließ zuerst die App und starte das Spiel neu. Die Ladehinweise sagen dasselbe.

## Siehe auch

- [Einen Fehler melden](DE-Reporting-A-Bug)
- [Die Verbindung mit AMS2](DE-Linking-With-AMS2)
- [Voraussetzungen und Kompatibilität](DE-Requirements-And-Compatibility)
- [Erforderliche AMS2-Einstellungen](DE-Required-AMS2-Settings)
- [Installation](DE-Installing)
- [Aktualisieren und deinstallieren](DE-Updating-And-Uninstalling)
- [Dein Ergebnis lesen](DE-Reading-Your-Results)
- [Gegner und Startfelder](DE-Rivals-And-Grids)
- [Wetter und Rennformat](DE-Weather-And-Race-Format)
- [Das Kalibrierungsrennen](DE-The-Calibration-Race)
- [Geld](DE-Money)
- [Special Events](DE-Special-Events)
- [Skins](DE-Skins)
- [Memories](DE-Memories)
- [Ohne Maus navigieren](DE-Navigating-Without-A-Mouse)
- [Fehlersuche im VR](DE-VR-Troubleshooting)
- [Bekannte Grenzen](DE-Known-Limitations)
- [Glossar](DE-Glossary)

---

[English](Troubleshooting) · [Español](ES-Troubleshooting) · [Português](PT-Troubleshooting) · [Italiano](IT-Troubleshooting) · **Deutsch** · [Français](FR-Troubleshooting) · [Русский](RU-Troubleshooting) · [한국어](KO-Troubleshooting)

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
