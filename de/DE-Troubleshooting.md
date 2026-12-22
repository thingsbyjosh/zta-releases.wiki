# Fehlersuche

Die Probleme, die tatsächlich gemeldet werden, was hinter jedem steckt und was dagegen hilft. Wo eine andere Seite ein Thema vollständig behandelt, wird es hier benannt und du wirst dorthin geschickt.

## Fang mit dem Protokoll an

**Log ansehen**, auf dem Bildschirm **Spielen** oder unter **Einstellungen** → **Support**, öffnet `%LOCALAPPDATA%\ZeroToApex\logs`. Darin liegen zwei Dateien, `zta_support.log` und `zta_engine.log`, und ein Bericht will beide.

Alles steht darin: jeder Startversuch, jeder beim Start gefundene oder fehlende Ordner, jedes abgerechnete Rennen, jeder Kauf, jede Schwierigkeitsänderung und jeder von der App gesendete Befehl, den das Spiel ablehnte, mit ausgeschriebenem Grund. Eine Zeile kommt hinein, wenn du das Kalibrierungsrennen, den Sponsoren-Shop, einen Vorrennen-Bildschirm eines Events, die Fahrererstellung, ein Angebot, deine Ergebnisse oder den Jahreswechsel öffnest, so lässt sich ein Fehler im Ablauf verorten. Fehler in der App kommen auch hinein, bis zu dreißig pro Sitzung, danach sagt das Log, dass es aufgehört hat, sie zu erfassen. Ein Foto, das nicht lädt, hinterlässt den genauen Pfad, der scheiterte.

Lies es, bevor du irgendetwas schreibst. Mehrere Fehler nennen dort ihre eigene Lösung, in klaren Worten: welches Lackierungspaket dein Startfeld weggeworfen hat, welches Programm auf dem Renderer des Spiels sitzt, welche Renneinstellungen nicht angekommen sind. Die Hälfte dieser Seite endet mit „lies das Protokoll", weil das Protokoll Ursachen kennt, die der Bildschirm nicht zeigen kann. [Einen Fehler melden](DE-Reporting-A-Bug) behandelt, was du sonst noch mitschicken solltest.

Merk dir den Ordnerpfad. Er ist an den Tagen der entscheidende, an denen die App gar nicht weit genug kommt, um **Einstellungen** zu erreichen.

## Die App selbst

**Etwas ist schiefgelaufen** – *Die App hat einen unerwarteten Fehler festgestellt. Er wurde im Support-Log erfasst (Einstellungen, Bereich Support). Ein Neustart behebt das meist.* – mit einem Knopf **App neu starten**. Das ist ein einzelner Bildschirm, der sich nicht zeichnen ließ, abgefangen, damit die App nicht stattdessen weiß und stumm wird. Bei einem sehr frühen Fehler erscheint der Text auf Englisch, selbst wenn die App auf Spanisch steht.

Eine App, die sich **ohne jedes Fehlerfenster** schließt, immer an derselben Stelle, ist etwas anderes, und gemeldet wird das bei der Fahrererstellung. Dieser Fall ist nicht gelöst. Gelöst ist das Schweigen: Wenn die native Seite der App stirbt, schreibt sie die vollständigen technischen Angaben in `app_panic.log` im Protokollordner und hinterlässt auf dem Weg nach unten einen Verweis im Support-Protokoll. Wenn das auf dich zutrifft: Lass den aktuellen Build einmal laufen, lass ihn sich schließen, und schick diese Datei. Sie ist die ganze Untersuchung.

Das Fenster öffnet dort wieder, wo du es verlassen hast, auf dem Monitor, auf dem du es verlassen hast, in der Größe, in der du es verlassen hast – und weicht auf einen angeschlossenen Monitor aus, wenn dieser fehlt. Eine App, die „nicht aufgegangen ist", ist also gelegentlich eine App, die auf einem Bildschirm aufgegangen ist, auf den du nicht geschaut hast.

## Ins Spiel kommen

Die Verbindung entsteht durch **Spielen** und durch nichts sonst. [Die Verbindung mit AMS2](DE-Linking-With-AMS2) hat die vollständige Abfolge. Das hier sind die fünf Arten, auf die es schiefgeht.

**AMS2 ist nicht rechtzeitig gestartet.** Die App wartet rund zwei Minuten darauf, dass das Spiel erscheint. Ein Virenscanner ist hier nicht die Ursache – der gibt dir ein anderes Fenster, siehe unten. Ursachen sind: Steam aktualisiert gerade, ein Shader-Neuaufbau nach einem AMS2-Patch, eine kalte langsame Festplatte, oder das Startfenster von Steam steht offen und wartet auf eine Antwort. Und die Meldung ist auch nicht das Ende des Versuchs: Die App hört weiter zu, also lass sie in Ruhe, wenn das Spiel noch lädt – sie öffnet sich von selbst, sobald das Spiel antwortet.

**Es hängt bei Verbinden… oder sagt, es sei nicht verbunden.** Die Verbindung ist ein Gespräch, und es kann langsam, abgelehnt oder schon belegt sein. Langsam ist das Häufige. **AMS2 läuft, ist aber nicht mit der App verbunden. Drücke AMS2 neu starten, um zu verbinden.** erscheint nach ein paar Sekunden ohne Antwort, und Automobilista 2 braucht weit länger, um sein Hauptmenü zu erreichen, diese Meldung über den Ladebildschirmen des Spiels bedeutet also, dass nichts falsch ist. In VR kann die Engine noch etwa fünfzehn Sekunden länger brauchen. Lass es: Die App kommt in dem Moment nach vorn, in dem das Spiel antwortet, und verbindet sich von selbst neu, wenn die Verbindung später abbricht. Nimm es erst ernst, wenn AMS2 eine Weile in seinem eigenen Hauptmenü sitzt.

Beim Abgelehnt-Fall lohnt sich eine Ursache: Nur eine Kopie des Spiels kann die Verbindung halten. Ein zweites, bereits mit dem Mod laufendes Automobilista 2 belegt sie, und das neue hat niemanden zum Reden. Schließ jede Kopie und drücke einmal **Spielen**. Die App neu zu öffnen oder neu zu laden ist dagegen unbedenklich – die frische Verbindung ersetzt die alte, statt sich dahinter anzustellen – und jede Verbindung wird beim Aufbau ins Support-Protokoll geschrieben.

**AMS2-Bridge konnte nicht gestartet werden.** Sicherheitssoftware hat sich die Dateien des Mods geholt. Das Fenster nennt drei Schritte in dieser Reihenfolge: **Öffne Windows-Sicherheit > Viren- & Bedrohungsschutz > Schutzverlauf und prüfe, ob Zero to Apex unter Quarantäne gestellt wurde.**, **Installiere nur über die offizielle GitHub-Version neu und prüfe danach deren SHA-256.** und **Falls sie blockiert wurde, melde die Datei bei deinem Sicherheitsanbieter als Fehlalarm.** Die Zeile darüber nennt, was gefehlt hat – **Die benötigte Zero-to-Apex-DLL fehlt.**, **Die Zero-to-Apex-DLL ist ungültig oder beschädigt.**, **Windows hat den Zugriff beim Start der AMS2-Bridge verweigert.** und ein Dutzend weitere. Kopier diese Zeile in deine Meldung; sie ist der Unterschied zwischen einer gelöschten Datei und einem Rechteproblem. Der nächste Abschnitt behandelt die Ausnahmen.

**AMS2-Version nicht unterstützt.** Diese Version braucht AMS2 V1.7.0 (Builds 1.7.0.24 und 1.7.0.25); auf dem Zweig `previousbuild` behalt Zero to Apex 0.8.2. Sonst wurde dein Spiel gepatcht, und der Mod ist noch nicht nachgezogen. **Nach einem Mod-Update suchen** ist normalerweise die Antwort. **Trotzdem fortfahren (auf eigenes Risiko)** spielt trotzdem, und kann sich der Mod nicht an diesen Build hängen, landest du in der App mit **Safe-Modus: Dieser AMS2-Build wird nicht unterstützt; Spielaktionen sind deaktiviert.**

**Mit drei Bildschirmen verbindet sich nichts.** Triple-Screen-Systeme werden unterstützt. Wenn der Mod durch die Menüs des Spiels läuft, misst er das Band, in dem das Spiel sein Menü tatsächlich zeichnet, sodass schwarze Ränder und ungewöhnliche Seitenverhältnisse abgedeckt sind, und er merkt sich das Gemessene fürs nächste Mal. Was Triple-Screen-Systeme aufhält, ist die Einstellung dahinter: Sie stehen meist in einem Vollbildmodus, und der Schritt **Anzeigeanforderung** im Assistenten wird erst grün, wenn er randlos liest. **Für mich beheben** setzt das bei geschlossenem Spiel und legt vorher eine Kopie deiner Anzeigekonfiguration an. Siehe [Erforderliche AMS2-Einstellungen](DE-Required-AMS2-Settings).

## Virenscanner: Ist das sicher, und was schließe ich aus?

Zwei Eigenschaften dieser App laden zu einer Erkennung ein, und keine davon ist ein Urteil über ihren Inhalt. Ihre Dateien sind bei jeder Veröffentlichung brandneu und fast niemand hat sie bisher ausgeführt, was für einen Scanner, der nach Reputation bewertet, schon allein reicht. Und um ins Spiel zu kommen, legt sie vor dem Start eine Datei namens `dinput8.dll` in deinen Automobilista-2-Ordner – ein Mod-Ordner, der in einen Spielordner schreibt, also genau das Muster, auf das ein Scanner ausgelegt ist. Außerdem verschieben sich Urteile, ohne dass jemand den Code angefasst hat: Eine Version, die sauber durchkam, kann einen Monat später von einer Engine markiert werden und von keiner anderen.

Prüfen, bevor du ausschließt. Lies **Schutzverlauf** in der Windows-Sicherheit, um zu sehen, was geholt wurde und wie es hieß, und vergleiche dann die SHA-256-Prüfsumme des Installationsprogramms mit der Liste, die zu dieser Veröffentlichung erschienen ist. Stimmt die Prüfsumme nicht, lösch die Datei und lade sie erneut von der offiziellen Release-Seite – das ist die Prüfung, die dir sagt, dass niemand die Datei auf dem Weg zu dir ausgetauscht hat. Stimmt sie, meld die Erkennung deinem Anbieter als Fehlalarm und schick uns den genauen Wortlaut und den Namen der Engine.

Erst dann lohnt sich eine Ausnahme, und drei Ordner decken alles ab, was die App anfasst:

| Ordner | Was darin liegt |
|---|---|
| Der Ordner, in den du die App installiert hast | Die App und die Dateien, die sie mitbringt |
| `%LOCALAPPDATA%\ZeroToApex` | Deine Karrieren, Einstellungen, erzeugten Bilder und Protokolle |
| Dein Automobilista-2-Ordner | Die eine zusätzliche Datei, die dort liegt, während du spielst, und die KI-Startfelder |

Schließ diese Ordner aus, nicht ein ganzes Laufwerk. Stell alles wieder her, was schon in der Quarantäne liegt, bevor du startest, denn eine Datei, die in Quarantäne war und dann nur teilweise zurückgestellt wurde, ist die übliche Ursache für den Fehler mit dem beschädigten Extraktionswerkzeug weiter unten. [Installation](DE-Installing) hat den Rest.

## Nach dem Update auf 0.8.3

Neue Autos und Strecken ohne Fotos oder ein Hinweis, dass die Spiel-Assets veraltet sind: Geh zu **Einstellungen** → **Spiel-Assets** → **Neu generieren**. Dass sich eine Karriere nach dem Öffnen in 0.8.3 unter 0.8.2 nicht benimmt, ist zu erwarten: Stell die Kopie von `saves` wieder her, die du vor dem Update gemacht hast.

## Der Bilder-Schritt beim ersten Start

**Generation failed:** mit einem Grund dahinter. Drei dieser Gründe sind benannt, und jeder braucht seine eigene Lösung.

| Was dasteht | Was zu tun ist |
|---|---|
| **The extraction tool needs the .NET Runtime for 64-bit Windows** | Installiere die .NET-Runtime, und zwar den x64-Build, dann **Erneut versuchen**. |
| **Nicht genug temporärer Speicherplatz (~10 GB während der Generierung nötig).** | Schaff Platz auf dem Laufwerk, auf dem Windows temporäre Dateien ablegt – meist dein Windows-Laufwerk, nicht das mit dem Spiel. |
| **The extraction tool that ships with the app (PCarsTools.exe) is damaged, so it cannot start.** | Neu installieren und den Installationsordner im Virenscanner freigeben. Eine abgebrochene Installation oder eine Datei in Quarantäne führt dazu. |

Nichts davon ist fatal. Du kannst den Schritt überspringen und mit Platzhalterfotos spielen, und **Einstellungen** → **Spiel-Assets** → **Neu generieren** erledigt es später. Es behält, was schon da ist, und erzeugt nur, was fehlt – ein zweiter Anlauf dauert also keine weiteren drei bis sechs Minuten.

## Während das Rennen aufgebaut wird

Ein Druck auf **Rennen** oder **Rent** übergibt das Spiel für ein paar Sekunden an den Mod. **Kurz die Hände weg** sagt, warum: *Wir gehen jetzt durch die Menüs von Automobilista 2 und schreiben dein Rennen in Custom Race. Solange das läuft, kann das Spiel unsere Klicks nicht von deinen unterscheiden – gib uns ein paar Sekunden.* Der Hinweis bittet außerdem um die zwei Dinge, die einen Aufbau wirklich zerstören: **Berühre weder Maus noch Tastatur noch Lenkrad, bis ALLES BEREIT auf dem Bildschirm steht. Ein Klick von dir landet im selben Menü und macht rückgängig, was wir gerade geschrieben haben.** und **Auch kein Alt+Tab von Hand. Die App tritt von selbst zur Seite und kommt zurück, wenn das Rennen vorbei ist.**

Dieser Hinweis hat einen Countdown und einen **Fortfahren**-Knopf, und er startet das Rennen von selbst, wenn der Countdown abläuft. **Er blockiert nie.** Wenn du also davorsitzt, ist der Start längst hinausgegangen, und was hängt, liegt dahinter im Spiel: Prüfe, ob AMS2 wirklich läuft, und lies die nächsten beiden Absätze. **Nicht mehr anzeigen** schaltet den Hinweis dauerhaft aus, **Einstellungen** → **Erinnerung vor dem Rennen** wieder ein.

**Setting up your race…** ist die Abdeckung, die der Mod im Spiel zeichnet, während er schreibt. Früher konnte sie lange stehen bleiben – ein paar Sekunden auf einer großzügigen Maschine, Minuten auf einer knappen –, weil der Mod den gesamten Speicher des Spiels nach den Behältern durchsuchte, in denen deine Einstellungen liegen, und zwar auf genau dem Thread, den das Spiel zum Zeichnen braucht. Darunter lief alles weiter: Die Einstellungen wurden angewendet und das Rennen startete, du konntest es nur nicht sehen. Diese Suche gibt es nicht mehr; der Mod nimmt diese Behälter vom Spiel entgegen, während er jedes Rennen aufbaut. Auf einem älteren Build ist **Wenig RAM (experimentell)** unten auf dem **Spielen**-Bildschirm dasselbe Mittel und gilt ab dem nächsten Start: *Turn ON if AMS2 freezes for a long time (and its RAM shoots up) when you hit Race.*

Wenn die Abdeckung sich hebt, sagt dir die Plakette darüber, wie es gelaufen ist. Lies sie, statt sie nur zu streifen.

| Plakette | Was sie bedeutet |
|---|---|
| **ALL SET** | *Your race is configured. Some of it will not show here until the race loads, so do not worry if something looks wrong: leave it and hit Start.* Nimm das wörtlich. Mehrere Werte erscheinen erst auf dem Custom-Race-Bildschirm, wenn das Rennen lädt, und sie von Hand zu „korrigieren" ist der Weg, aus einem guten Rennen ein schlechtes zu machen. |
| **CHECK THE SETUP** | *We could not apply everything. Check this before hitting Start:*, gefolgt von den Gruppen, die nicht angekommen sind – **RACE**, **Rivalen**, **KI-Schwierigkeit**, **Wetter**, **Startzeit**, **START**, **Boxenregeln**, **PRACTICE / QUALI**, **CAR**, **TRACK**. Stehen **CAR** oder **TRACK** in dieser Zeile, ist das Rennen nicht das, was dein Kalender sagt, und bei diesem lohnt es sich, zurückzugehen. |
| **SHARED MEMORY OFF** | *This race will NOT be scored: the mod cannot see it start or finish.* Diese schlägt die beiden anderen, weil sie als einzige das ganze Rennen sinnlos macht. Die Lösung kommt mit: *AMS2 > Options > System > Shared Memory = "Project CARS 2", then restart the game*. |

Drei Dinge sorgen dafür, dass Einstellungen nur halb ankommen, und alle drei fühlen sich an wie ein Mod, der sich danebenbenimmt.

**Ein aktives Preset in deinem Spiel.** Ein Preset filtert die Streckenliste und schreibt seine eigenen Regeln in denselben Custom-Race-Bildschirm, in den der Mod schreibt. Ist eines an, ist die Ortsliste kurz und unter dem Streckenfoto sitzen zwei zusätzliche Knöpfe. Schalte den Preset-Filter aus, bevor du aus der App heraus startest. Das ist das Erste, was du prüfen solltest, wenn ein Rennen mit einer Regel oder einer Strecke hochkommt, die du nicht gewählt hast, und es verstärkt sich mit jedem Feld, das unter **Einstellungen** → **Rennkonfiguration** auf **Übernommen** steht, denn das lässt bewusst stehen, worauf Custom Race zuletzt gesetzt war – Preset-Reste eingeschlossen.

**Von Hand im Spiel etwas ändern zwischen zwei Starts.** Hast du selbst ein anderes Auto oder eine andere Strecke gewählt oder den Gegnereditor geöffnet, konnte der nächste automatische Aufbau früher an eine Stelle schreiben, die das Spiel nie liest: alle Prüfungen grün, auf dem Bildschirm weiterhin deine manuelle Auswahl, und geladen wurde die falsche Kombination. Der Mod merkt jetzt, dass eine manuelle Änderung stattgefunden hat, und nimmt statt der Abkürzung den langen Weg. Aus dem Rennbildschirm des Spiels herauszugehen und dasselbe Rennen erneut anzuwenden, erzeugte früher ebenfalls ein falsches **CHECK THE SETUP**; auch das ist weg.

**Ein VR-Start mit unsichtbarem Desktop-Fenster.** Der Mod steuert das Desktop-Fenster des Spiels. Minimiert, verdeckt oder nie gezeichnet, kommen die Schreibvorgänge nur halb an. Halte das Spiegelfenster von AMS2 auf dem Bildschirm, während der Aufbau läuft. [Fehlersuche im VR](DE-VR-Troubleshooting) hat den Rest.

Eine Warnung ist gar keine: An einem Multiclass-Wochenende übernimmt das Spiel, wie die Gegner auf die Klassen verteilt werden, deshalb ist es zu erwarten, dass **Rivalen** anders zurückgelesen wird. Das Protokoll sagt das in einer ruhigen Zeile, statt Alarm zu schlagen.

## Ruckler, Einfrieren und Bildraten

Ein blockiertes AMS2-Fenster, während die App dahinter arbeitet, ist die Speichersuche von oben. Das ist der große Fall, und er ist behoben.

Zyklisches Mikroruckeln, *solange die App läuft*, weg, sobald sie es nicht tut, hatte drei getrennte Ursachen, und alle drei sind geschlossen. Die Angebotsliste wurde bei jedem Auffrischen des App-Zustands von Grund auf neu gebaut, ungefähr alle anderthalb Sekunden, im Thread des Spiels, ein ganzes Rennen lang, nur um ein Abzeichen zu zählen. Die automatische Menünavigation versuchte weiter, den Custom-Race-Bildschirm zu erreichen, nachdem das Rennen schon lief. Und ein Hook, der sich nicht installieren ließ, wurde in der Renderschleife des Spiels wiederholt, was deine Bildrate glatt halbieren konnte.

Im VR ist meist das Headset-Panel die Ursache. Bei weggeräumtem Panel wurde die App weiterhin Bild für Bild für niemanden abgegriffen und kopiert; auf Oculus wurde ein Abgriff, der nicht starten konnte, jede Sekunde auf dem Render-Thread des Headsets wiederholt; und eine veraltete Kopie der geteilten Daten des Spiels ließ das Panel ein ganzes Rennen lang ausgeklappt und übermittelte ein Fenster, das niemand sehen konnte. Alle drei sind behoben, und das Panel folgt jetzt der Wahrheit: weg, wenn die Sitzung beginnt, zurück, wenn du ins Menü zurückkehrst.

Ruckeln, das zusammen mit **anderen Sim-Hilfsprogrammen** auftritt, ist ein anderes Problem, und der Weg hinein ist das Protokoll. Alles, was sich um den Renderer des Spiels legt – Aufnahme- und Streaming-Overlays, NVIDIA Smooth Motion, Übersteuerungen der NVIDIA App –, konkurriert mit dem Panel des Mods im Spiel. Findet der Mod so etwas beim Start, schreibt er die Lösung namentlich ins Support-Protokoll, bis hin zum genauen Schalter: *NVIDIA App > Graphics > Automobilista 2 > Smooth Motion OFF, then restart the game*. Dieselbe Umhüllung sorgt auch dafür, dass Ladeabdeckung und Plakette überhaupt nicht erscheinen – ein Rennen, das sich scheinbar ohne Abdeckung und ohne Plakette selbst aufbaut, ist derselbe Befund.

Wenn deine Maschine ein volles Startfeld schlicht nicht bewegen kann, ist das kein Fehler, und es gibt eine Einstellung dafür: **Einstellungen** → **Leistung** → **Max. Autos auf der Strecke**, mit **Kein Limit**, **32**, **24**, **20** und **16**. *Größere Felder werden auf diese Zahl gekürzt. Kleinere bleiben unangetastet, und an einem Multiclass-Wochenende teilen sich die Klassen das Limit.* Es gilt ab dem nächsten Start, und die gelbe Zeile nach der Änderung sagt das: **Neues Limit gespeichert. AMS2 liest es beim Start – ist das Spiel gerade offen, starte es neu, um mit diesem Limit zu fahren.**

## Das Rennen wurde nicht gezählt

Zwei Regeln erklären die meisten dieser Fälle.

**Ein Rennen wird über Shared Memory gewertet.** Es muss auf **Project CARS 2** stehen; sonst warnt dich die App, auch wenn ein anderes Programm den Kanal angelegt hat. Ist es aus, sieht der Mod die Session nie starten und dich nie die Linie überqueren, es gibt also kein Ergebnis, kein Preisgeld, keine XP und keine Meisterschaftspunkte. Du bist trotzdem gefahren; es existiert bloß nicht. Die App sagt das in einem orangefarbenen Banner, **Shared Memory in AMS2 deaktiviert** — *Ohne sie kann der Mod keine Ergebnisse lesen oder Rennen abrechnen. Aktiviere sie in AMS2: Options → System → Shared Memory = „Project CARS 2", dann Spiel neu starten.* — und das Spiel sagt es in der Pille, bevor du Start drückst. Siehe [Erforderliche AMS2-Einstellungen](DE-Required-AMS2-Settings).

**Ergebnisse warten darauf, dass du das Rennen verlässt.** Die Ziellinie zu überqueren öffnet **Ergebnisse** nicht; die Sitzung zu verlassen tut es. Während du fährst, zeigt die App **Rennen gestartet** mit **Warte auf das Ende des Rennens…**. Geh zurück ins Hauptmenü von AMS2, und die App kommt mit deinem Ergebnis nach vorn. Zwei Dinge überspringen dieses Warten: ein simuliertes Rennen, das keine Sitzung zum Verlassen hat, und ein Spiel, das nicht mehr antwortet – dort gibt die App ihm ein paar Sekunden und öffnet das Ergebnis dann trotzdem, statt dich zu bitten, ein Rennen zu verlassen, das es nicht mehr gibt.

**Das Rennen, das endet, muss das Rennen sein, das gestartet wurde.** Der Mod vergleicht Strecke und Klasse der endenden Sitzung mit denen, die er geschrieben hat. Hast du eines von beiden nachträglich in den Menüs des Spiels geändert, ist das ein anderes Rennen, und es wird bewusst nicht gewertet – kein Ergebnis, kein verbrauchter Lauf, nichts in deiner Karriere. Das Protokoll nennt beide Seiten der Abweichung, wenn es passiert.

Es gibt außerdem einen selteneren Fehler, den man benennen sollte, weil er die Meldung „passiert mir ab und zu" erzeugt hat: Das Spiel setzt bei einem Sitzungswechsel einen internen Zähler zurück, und der Mod benutzte diesen Zähler, um zu wissen, ob er ein halb geschriebenes Bild erwischt hatte. Landete er auf der falschen Seite dieses Zurücksetzens, wurde jeder einzelne Lesevorgang abgelehnt, still, für den Rest des Rennens – ein gewonnenes Rennen und nichts aufgezeichnet. Das ist behoben.

**Das Kalibrierungsrennen wird immer wieder verlangt.** Seine Sperre löst sich, wenn das Rennen abgerechnet ist, alles oben Gesagte gilt also auch hier. Zusätzlich muss der Führende über die Linie kommen. [Das Kalibrierungsrennen](DE-The-Calibration-Race) hat die Einzelheiten.

**Das Ergebnis kam falsch heraus, nachdem du in die Box zurückgefahren bist.** In die Garage zurückzukehren ist eine Aufgabe: AMS2 markiert dich als ausgeschieden, der Mod schreibt **DNF**, und du bekommst keine Punkte statt der Position, auf der du unterwegs warst. Wenn du früh fertig bist und das Rennen ehrlich abgerechnet haben willst, nimm das spieleigene **Simulate to end**, bevor du die Sitzung verlässt – dafür ist der Ladehinweis *Finished early? Press 'Simulate to end' to settle the race* da. Steigst du aus, während das Rennen noch läuft, rechnet der Mod aus dem Bild ab, das er gerade hielt, und er frischt dieses Bild bis zum Moment deines Ausstiegs auf – geschrieben wird also die letzte Wertung, die er gesehen hat, und nicht der Augenblick, in dem du ausgestiegen bist. Eine verwandte Merkwürdigkeit ist behoben: An der Ziellinie schwenkt AMS2 seine Kamera auf ein anderes Auto, und das Ergebnis konnte von demjenigen abgelesen werden, bei dem die Kamera gelandet war – fremde Position, fremde beste Runde, ein DNF, das nicht deines war. Deine Zeile wird jetzt über deinen eigenen Namen gefunden. [Dein Ergebnis lesen](DE-Reading-Your-Results) behandelt, was die Abrechnung sehen kann und was nicht.

**Du gewinnst alles, ohne zu fahren.** Das ist **Rennsimulation (Debug)**, und es tut genau, was es sagt: *races don't launch in the game; the mod generates the result (mostly podiums, can fail) to test career progression*. Rennen starten also nicht im Spiel, sondern der Mod erzeugt das Ergebnis, um den Karrierefortschritt zu testen. Achte auf **Rennsimulation: AN** auf dem **Spielen**-Bildschirm oder auf die Markierung **SIM**; derselbe Schalter steht in **Einstellungen**. Schalte ihn aus, und das nächste Rennen startet wirklich.

## Bekannte Probleme von 0.8.3

Nicht erfasste Rennen, ein Absturz beim Start und nicht ankommende Einladungen sind bekannt und noch offen. Ebenso ein paar andere: siehe [Bekannte Grenzen](DE-Known-Limitations). Passiert dir eines, schick dein Log.

## Zahlen, die falsch aussehen

**Rating und Reputation sind zwei Zahlen.** In der Ecke steht **RATING**, dein sportliches Niveau. Reputationspunkte sind das **REP**, das du in den **Ergebnissen** siehst. [Glossar](DE-Glossary) legt sie nebeneinander.

**P0 und 0 Punkte in einer Meisterschaft, in der du eingeschrieben bist.** Keine gelöschte Saison. **MY CHAMPIONSHIPS** zeigt deinen Platz in der Serientabelle, und in dieser Tabelle stehst du erst, wenn ein Lauf der Serie abgerechnet ist – eine Serie, in der du eingeschrieben bist, aber noch nicht gefahren, liest sich also als Null. Sie füllt sich mit deinem ersten abgerechneten Lauf; steht dort nach einem gefahrenen Lauf immer noch Null, wurde dieser Lauf nicht abgerechnet, und der Abschnitt darüber ist die richtige Stelle zum Nachsehen. Jede Tabelle wird zum Jahreswechsel bewusst geleert – die Abschlussplatzierung der letzten Saison ist abgelegt, nicht verloren.

**Schaden berechnet für ein Auto, das du nie gefahren bist.** Zwei verschiedene Dinge tun das, und [Geld](DE-Money) trennt sie. Die **Insurance premium** bei **Season end** wird für jeden Vertrag berechnet, den du beim Jahreswechsel hältst, auch für einen für eine noch nicht begonnene Saison unterschriebenen, sie kann also vor dem ersten Lauf dieses Cockpits kommen. Schaden aus einem neu gestarteten Versuch ist etwas anderes und wird nicht mehr berechnet: Die Reparaturrechnung wird von einer frischen Basis gemessen, die an jeder Startlinie genommen wird, es wird also nur das zählende Rennen berechnet, und ein sauberer letzter Lauf zählt als sauber.

**Jedes Rennen ist länger als der Tank.** Das war ein echter Fehler: Der Multiplikator maß gegen einen festen Maßstab statt gegen das Rennen, das du tatsächlich gefahren bist, sodass ein Rennen über vierzehn Runden Sprit für einundzwanzig Runden verlangte. Er folgt jetzt allein deiner Distanzwahl und kann nie mehr als eine Tankfüllung verlangen.

**Das Kalibrierungsrennen hat Sprit für eine Runde.** Gleicher Fehler, gleiche Lösung. Die Kalibrierung ist ein festes kurzes Rennen, das immer seine volle Distanz fährt, für sie wird also nichts skaliert. Siehst du es noch, stell **Kraftstoffverbrauch** unter **Einstellungen** → **Rennkonfiguration** → **Automatische Rennmultiplikatoren** auf **Übernommen**.

**Reifen verschleißen nie.** Steht **Reifenverschleiß** auf **An**, gilt *volle Distanz bleibt x1, kürzere skalieren bis x5*, ein volles Rennen läuft also mit authentischem Verschleiß, und ein kurzes wird passend angehoben. Bleiben die Reifen das ganze Rennen frisch, steht der Schalter auf **Übernommen**, und deine eigene Einstellung in Automobilista 2 läuft. So oder so wird deine globale Einstellung nach jedem Rennen zurückgesetzt. [Wetter und Rennformat](DE-Weather-And-Race-Format) hat die Vorschauzeile, die dir vor dem Start beide Achsen nennt.

## Das Startfeld auf der Strecke

Automobilista 2 hängt jeden KI-Fahrer über den Namen der Lackierung an ein Auto. Passt dieser Name zu keiner tatsächlich installierten Lackierung, wirft das Spiel den gesamten Eintrag dieses Autos weg und setzt einen eigenen Fahrer mit Standardfähigkeiten hinein – ohne Fehlermeldung, ohne Warnung, und alles, was du merkst, ist, dass sich die KI seltsam anfühlt und die Namen fremd sind. Der Mod vergleicht jedes Rennen das echte Startfeld mit dem, was er geschrieben hat, und schreibt Ursache und Lösung ins Support-Protokoll, wenn zu wenige der beurteilbaren Autos von uns sind. Bei einem kurzen Startfeld oder einem einzelnen generischen Lückenfüller bleibt er still, denn beides ist normal.

| Symptom | Was dahintersteckt |
|---|---|
| Die Namen im Rennen sind nicht die, die die App zeigt | Die App lädt geänderte Aufstellungen im laufenden Spiel neu. Ist das gescheitert, bietet **Die Aufstellungen auf der Strecke sind veraltet** den Knopf **AMS2 jetzt neu starten** und erledigt es für dich. |
| Das ganze Feld besteht aus anonymen Fahrern des Spiels | Das Startfeld wurde verworfen. Meist ein Lackierungspaket, das die Lackierungen umbenannt hat, auf die unser Startfeld zeigt. Entferne oder deaktiviere es, oder erzeuge die Startfelder in **Einstellungen** neu, und starte dann das Spiel neu. Das Protokoll listet die Fahrer auf, die es nicht erkannt hat. |
| Nur bestimmte Strecken tun das – Monza, Le Mans, die Ovale | Diese Strecken fahren ein anderes Aero-Kit, und das Spiel sucht das Startfeld dann unter einem anderen Klassennamen. Das ist ein anderer Befund als der obige, und das Protokoll sagt das ausdrücklich, denn dich Skins deinstallieren zu schicken, die nichts damit zu tun hatten, war der alte Fehler. Das Startfeld wird für jede uns bekannte Variante geschrieben; rutscht doch eine durch, druckt das Protokoll den Klassennamen zum Melden. |
| Derselbe Fahrer taucht zweimal auf, mit einer Zahl hinter dem Namen | Eine Klasse, in der die Karriere nie fährt, hat kein Meisterschaftsfeld hinter sich, ihr Startfeld wiederholt also eine kurze Besetzung über die Lackierungen und nummeriert sie durch, damit die Namen eindeutig bleiben. In einer Karriereklasse taucht jede Person genau einmal auf, und die Wertung zählt einen Fahrer pro Lauf einmal – sein bestes Ergebnis –, so oft ein Startfeld ihn auch aufführt. |
| Ein Rivale zeigt eine Kennung statt eines Namens – ein kurzes Kürzel und eine lange Zahl | Ein Fahrer, den die Welt bei einem Jahreswechsel erfunden hat und dessen Name sich nicht aufbauen ließ; er taucht deshalb ab deiner zweiten Saison auf. Meldenswert, mit Saison und Serie. |

[Gegner und Startfelder](DE-Rivals-And-Grids) erklärt, woher jedes Feld kommt und warum die Größe des Startfelds festgelegt ist.

## Knöpfe, die nichts tun

**Ein Angebot unterschreiben.** Eine abgelehnte Unterschrift wird auf dem Bildschirm benannt, etwa wenn dir die Lizenz fehlt: **You need the {licence} first** oder **Du brauchst zuerst die Superlizenz dieser Meisterschaft**. Öffne **Profil** → **Rennlizenzen**, um zu sehen, was fehlt. Siehe [Angebote](DE-Offers) und [Verträge](DE-Contracts).

**Einen Vertrag von mehreren kündigen.** Es gibt absichtlich keinen einzelnen Knopf, der alle beendet. Jede Vertragskarte trägt ihr eigenes **Vertrag kündigen**, unter **Paddock** → **Meine Verträge**. Siehe [Verträge](DE-Contracts).

**Kalenderläufe, die den Klick verweigern.** Einige Meisterschaften, darunter Formel Eins, WEC, IMSA GTP, Indycar und die GT- und Prototypenfelder der Werksära, sind geschlossene Felder, in die du nicht allein kommst, und der Kalender zeigte sie früher als verfügbar an und verweigerte dann stillschweigend. Jetzt sagen sie **Auf Einladung**, mit dem Weg hinein: dem Text auf der Karte. Teams besetzen diese Cockpits aus dem **Paddock**. Erinnerungsläufe derselben Klassen waren versehentlich in diesem Netz gefangen und sind wieder offen, weil das Ticket einer Erinnerung das Auto ist, kein Vertrag. Läufe können auch **Erfordert Superlizenz**, eine fehlende Rennlizenz, **Erfordert DLC** oder **Ein Rennen pro Tag** tragen.

**Sonderveranstaltungen, in die du nicht kommst.** Eine Veranstaltungskarte ist nur anklickbar, solange sie läuft, spielbar ist und ihre Inhalte installiert sind. Kommende und beendete Karten sind bewusst nicht anklickbar, und die Markierung darauf sagt, welcher Fall vorliegt. **NEEDS {product}** oder **FEHLENDER INHALT** heißt, dass die Veranstaltung auf einer Strecke oder Klasse läuft, die du nicht besitzt, und sobald du sie besitzt, öffnet sie sich von selbst. Eine Veranstaltung nur für Unterstützer ist anklickbar und führt dich zu Patreon. Eine, die sich nicht aufbauen lässt, gibt dir **Event konnte nicht eingerichtet werden**. Siehe [Special Events](DE-Special-Events).

**Open event in einer Einladungsmail, die nichts tat.** Das gab es wirklich. Der Knopf schlug die Veranstaltung in der beim Start geladenen Liste nach, und diese Liste wurde einmal gelesen, während die frische Fassung noch heruntergeladen wurde – verlorst du dieses Rennen, war der Knopf die ganze Sitzung über tot, ohne Fehlermeldung irgendwo. Die Liste wird jetzt in dem Moment neu gelesen, in dem der Download ankommt, und eine Veranstaltung, die sich trotzdem nicht finden lässt, wird mit dem Gesuchten ins Support-Protokoll geschrieben. Beachte außerdem: Eine frisch heruntergeladene Veranstaltung erscheint nicht in einem bereits laufenden AMS2; sie ist nach einem Neustart des Spiels da.

**Ein installiertes Skin-Paket, das nicht INSTALLED anzeigt.** Die Markierung bezieht sich nicht auf die abgelegte Datei, sondern auf die Lackierungen in deinem Spiel: Sie zählt, wie viele Lackierungen des Pakets tatsächlich gefunden werden. Starte zuerst AMS2 neu, denn das Spiel liest Lackierungen nur beim Start, und weder die Markierung noch die echte Vorschau erscheint vorher. Verweigert es sich weiterhin, tragen die Lackierungen in deinem Spiel nicht die Namen, die dieses Paket mitbringt, oder es wurde danach ein zweites Paket für dasselbe Auto installiert – bei zwei Paketen für ein Auto bekommt nur das die Markierung, das zu mehr Lackierungen passt. Ein installiertes 7-Zip betrifft nur das Entpacken des Archivs, und der Fall ohne 7-Zip sagt das ausdrücklich: **Zum Entpacken der Datei wird 7-Zip benötigt, und es wurde auf diesem PC nicht gefunden. Installiere es und zieh das Paket erneut hierher.** Siehe [Skins](DE-Skins).

## Namen und Beschriftungen, die falsch aussehen

**Post mit einem internen Streckennamen.** Post nach dem Rennen, **Zeiten** und das Rennprotokoll druckten früher Ort und Variante aneinandergeklebt – „Silverstone Silverstone_Intl_2019". Sie werden jetzt sauber zusammengesetzt, du bekommst also den lesbaren Namen. Einträge, die bereits in einer alten Karriere stehen, behalten den alten Text.

**Eine Klasse in der falschen Disziplin.** Die Disziplin ist das, was Serien zu Familien gruppiert und sie in **Rennen** und **Baum** einfärbt. Sie wird aus der Serie hergeleitet, wo das funktioniert, und ausdrücklich festgelegt, wo die Herleitung danebenlag; eine Reihe von Serien, die früher in die Einsitzer fielen – Tourenwagen-Cups, Einstiegsleitern, GT-Markenpokale, Prototypen –, ist jetzt ausdrücklich benannt. Kartcross ist Rallycross, die Caterhams sind die Einstiegsleiter, und beides passt überall zusammen. Landet doch noch eine in der falschen Familie, meld den Seriennamen. Siehe [Serien und Epochen](DE-Series-And-Eras).

**Erinnerungen, die dir mehrere Väter geben.** Behoben. **Erinnerungen** leitet den Platz jeder Ära in deinem Stammbaum aus dem Geburtsjahr auf deiner Fahrerkarte ab, und zwei Ären, die in dieselbe Generation fielen, wurden beide dein Vater genannt. Nur das jüngste Jahrzehnt einer Generation ist jetzt die direkte Linie – Vater, Großvater, Urgroßvater –, und der Rest dieser Generation sind deine Onkel und Großonkel, sodass sich der Baum als eine Familie liest. Ein anderes Geburtsjahr auf deiner Karte verschiebt den ganzen Baum, und das ist so gewollt und kein Fehler. Siehe [Memories](DE-Memories).

## Lenkräder, Gamepads und Eingaben

**Dein Lenkrad geht im Spiel nicht mehr.** Fang hier an, denn es ist fast immer dasselbe. Der Mod kommt über eine Datei in Automobilista 2 hinein, die die App vor dem Start neben die ausführbare Datei des Spiels legt, und diese Datei heißt `dinput8.dll` – ausgerechnet die Windows-Bibliothek, über die das Spiel Lenkräder und Pedale liest. Unsere reicht jeden Aufruf direkt an die Windows-eigene Kopie weiter, die Eingaben laufen also unangetastet durch; eine veraltete oder beschädigte Fassung dieser Datei ist dagegen ein totes Lenkrad.

Drei Tatsachen machen die Lösung offensichtlich:

- Die App nimmt diese Datei wieder heraus, wenn du sie schließt, Alt+F4 eingeschlossen, und räumt beim nächsten Start einen Rest weg, falls sie abgeschossen statt geschlossen wurde. Windows löscht keine Datei, die das Spiel geöffnet hält – läuft AMS2 also noch, wartet die App auf dessen Ende; überlebt das Spiel diese Wartezeit, erledigt es der nächste Start der App.
- Ein Druck auf **Spielen** schreibt jedes Mal eine frische Kopie. Ein AMS2-Update, das sie löscht, gefährdet nichts – das nächste **Spielen** legt sie zurück.
- AMS2 direkt aus Steam zu starten, mit geschlossener App und ohne diese Datei, ist dein schlichtes, unmodifiziertes Spiel. Das ist der Test, ob der Mod überhaupt beteiligt ist.

Also: AMS2 schließen, dann die App einmal öffnen und schließen, dann AMS2 aus Steam starten und das Lenkrad prüfen. Funktioniert es, starte wieder über **Spielen**. Liegt die Datei bei geschlossener App noch im Spielordner, lösch sie von Hand. Und hattest du schon eine eigene `dinput8.dll` aus einem anderen Mod, überschreibt unsere sie nie: Deine wird unter demselben Namen mit `.ztobak` am Ende beiseitegeschoben und zurückgelegt, wenn unsere geht, und solange unsere da ist, reicht der Mod alles durch deine durch, damit sie weiter funktioniert. [Aktualisieren und deinstallieren](DE-Updating-And-Uninstalling) listet alles auf, was der Mod in deinen Spielordner schreibt und wer jedes Teil zurücknimmt.

**Dein Lenkrad steht nicht in der App.** Das ist etwas völlig anderes, und es ist kein Fehler. **Einstellungen** → **Controller / Lenkrad** zeigt, was die App sehen kann, und ein Gerät gilt als abwesend, bis du es anfasst: **Noch kein Gerät erkannt. Drück eine Taste an deinem Controller oder Lenkrad, während dieses Fenster im Vordergrund ist: Der Browser zeigt ein Gerät erst dann an.** Drück etwas, während die App im Vordergrund ist, und es erscheint, samt live angezeigtem Knopf oder Achse als **Taste** oder **Axis** mit einer Zahl. Belegungen werden je Gerät gespeichert, ein Rig mit Lenkrad, Gamepad und Buttonbox hält also drei getrennte, und **Auf Standard zurücksetzen** setzt nur die zurück, die du gerade ansiehst. Das Steuerkreuz eines Lenkrads kommt als Achse an und wird als solche angenommen. Siehe [Ohne Maus navigieren](DE-Navigating-Without-A-Mouse).

**Noch eine Eingaberegel, für den Aufbau selbst.** Solange **Setting up your race…** auf dem Bildschirm steht, kann das Spiel deine Klicks nicht von denen des Mods unterscheiden, und ein Stupser ans Lenkrad landet im selben Menü. Genau darum bittet **Don't touch the mouse, keyboard or wheel until you see ALL SET on screen.**

## Wenn etwas nicht stimmt

- **„Es sagt AMS2 ist nicht rechtzeitig gestartet, dabei hatte ich sogar den Virenscanner aus"** – ein Virenscanner erzeugt das Fenster **AMS2-Bridge konnte nicht gestartet werden**, nie eine Zeitüberschreitung. Eine Zeitüberschreitung ist ein langsames Steam, ein Startfenster, das auf eine Antwort wartet, oder ein abgebrochener Start. Lass die App offen; sie verbindet sich, sobald das Spiel endlich antwortet.
- **„Es bleibt ewig auf Verbinden… stehen"** – prüfe, ob AMS2 wirklich in seinem Hauptmenü steht und nicht hinter dem Startfenster von Steam, und ob nur eine Kopie des Spiels offen ist. Bei zwei Kopien verbindet sich keine.
- **„Mein Scanner nennt es einen Virus. Ist das sicher, und was schließe ich aus?"** – vergleiche zuerst die SHA-256-Prüfsumme des Installationsprogramms mit der Liste der Veröffentlichung, dann meld die Erkennung deinem Anbieter. Willst du trotzdem eine Ausnahme, sind es drei Ordner: der Installationsordner, `%LOCALAPPDATA%\ZeroToApex` und dein Automobilista-2-Ordner.
- **„Das Spiel war nach dem Druck auf Rennen minutenlang im Hauptmenü eingefroren"** – die Speichersuche hinter **Setting up your race…**. Sie ist weg. Auf einem älteren Build schalte **Wenig RAM (experimentell)** ein und starte neu.
- **„Ich hänge auf dem Hände-weg-Bildschirm fest"** – dieser Hinweis blockiert nie: Er zählt herunter und startet das Rennen selbst, und **Fortfahren** überspringt ihn. Was hängt, ist der Start dahinter. Prüfe, ob AMS2 läuft, und lies das Support-Protokoll.
- **„Die Plakette sagt CHECK THE SETUP"** – lies die zweite Zeile, die die nicht angekommenen Gruppen nennt. Ein im Spiel aktives Preset, eine manuelle Änderung in dessen Menüs oder ein verdecktes Desktop-Fenster im VR sind die drei üblichen Gründe.
- **„Es gab überhaupt keine Abdeckung und keine Plakette"** – etwas legt sich um den Renderer des Spiels. Das Support-Protokoll nennt es, und bei NVIDIA Smooth Motion nennt es auch den Schalter.
- **„Ich habe gewonnen und nichts wurde aufgezeichnet"** – Shared Memory. Die Plakette vor dem Start hätte **SHARED MEMORY OFF** gezeigt. Setz es in AMS2 und starte das Spiel neu.
- **„Die App wartet immer noch, dabei bin ich längst fertig"** – die Ziellinie zu überqueren heißt nicht, die Sitzung zu verlassen. Geh zurück ins Hauptmenü von AMS2, und die App kommt mit deinem Ergebnis nach vorn.
- **„Ich bin in die Box zurückgefahren und es wurde ein DNF geschrieben"** – in die Garage zurückzukehren ist eine Aufgabe. Nimm **Simulate to end**, wenn du früh fertig sein willst.
- **„Meine Meisterschaft zeigt P0"** – du hast in dieser Serie noch keinen Lauf abgerechnet. Es ist keine verlorene Saison.
- **„Die App sagt, ich brauche eine Lizenz"** - siehe **Profil** → **Rennlizenzen**.
- **„Ich gewinne ständig, ohne zu fahren"** – **Rennsimulation (Debug)** ist an. Schalte es auf dem **Spielen**-Bildschirm oder in **Einstellungen** aus.
- **„Die KI benimmt sich seltsam, und ich erkenne die Namen nicht"** - starte zuerst AMS2 aus der App neu. Bleibt es, wurde das Feld verworfen, und das Support-Log nennt den Grund.
- **„Ein Meisterschaftslauf öffnet nicht"** – achte auf **Auf Einladung**, **Erfordert Superlizenz**, **Erfordert DLC** oder **Ein Rennen pro Tag** darauf.
- **„Die App schließt sich ohne Fehlermeldung"** – lass den aktuellen Build einmal laufen, lass ihn sich schließen, und schick `app_panic.log` aus dem Protokollordner mit deiner Meldung.
- **„Mein Lenkrad ist nach einem Update im Spiel gestorben"** – schließ AMS2, öffne und schließ die App einmal, damit sie die Datei aus dem Spielordner räumt, und probier das Spiel dann direkt aus Steam.
- **„Mein Lenkrad steht nicht in den Einstellungen"** – drück einen Knopf daran, während das App-Fenster im Vordergrund ist. Vorher erscheint nichts.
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

_Zero to Apex 0.8.3 - page reviewed 2026-12-22._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
