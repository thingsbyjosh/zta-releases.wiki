# Fehlersuche im VR

Was zu prüfen ist, wenn das Headset leer bleibt, wenn ein Rennen halb geschrieben herauskommt oder wenn dein Rig-Werkzeug in dem Moment aufhört zu arbeiten, in dem du aus der App heraus startest.

## In der App verbunden, im Headset nichts

**Verbunden** auf dem **Spielen**-Bildschirm heißt genau eines: App und Spiel haben sich gefunden. Das Panel im Headset ist eine eigene Maschinerie, mit eigenem Schalter, eigenen Bedingungen und eigenen Arten zu scheitern. **Verbunden** bei leerem Headset ist deshalb kein Widerspruch. Es heißt, dass die Hälfte, die deine Karriere trägt, funktioniert – und die Hälfte, die sie vor dir zeichnet, nicht.

Gib der Verbindung einen Moment, bevor du etwas annimmst. In VR braucht die Engine ungefähr fünfzehn Sekunden länger zum Antworten als beim flachen Start, weil das Spiel noch lädt, während die App fragt. In dieser Zeit kannst du **AMS2 läuft, ist aber nicht mit der App verbunden. Drücke AMS2 neu starten, um zu verbinden.** sehen, und es bedeutet gar nichts. Es erledigt sich von selbst.

Dann arbeite diese Liste ab. Die ersten beiden Punkte erklären das meiste.

**Erst Play drücken, dann das Headset aufsetzen.** Das Panel startet mit **Spielen**, nicht mit dem Öffnen der App. Diese Reihenfolge ist Absicht: Eine App, die geöffnet wird, bevor das Headset auf ist, findet kein Headset, scheitert einmal und ließe dich für den Rest der Sitzung ohne Panel stehen. An **Spielen** gebunden, wird die natürliche Reihenfolge zur richtigen – drücken, dann das Headset aufsetzen, während Automobilista 2 lädt. Nach dem Druck sucht die App rund zwei Minuten lang weiter.

**Der Schalter wird beim Start gelesen.** Neben **Spielen** muss **Spielstart-Modus** (der Startmodus für das Spiel) auf **VR** stehen, was den Optionsblock darunter aufklappt, und **VR-Overlay-Panel** in diesem Block muss **An** anzeigen. Seine eigene Beschreibung endet mit dem Teil, den die meisten überlesen: *It deploys in the menus and retracts while you drive. Takes effect the next time you launch the game.* Ihn bei laufendem Spiel einzuschalten, ändert also nichts bis zum nächsten Start. Für die **VR-Bestätigungstaste** gilt dasselbe.

**Choose in Steam aktiviert im Headset gar nichts.** Von den drei Einträgen unter **VR-Runtime** bringen nur **SteamVR** und **Oculus VR** überhaupt etwas in dein Headset. **In Steam wählen** gibt die Entscheidung an das Startfenster von Steam ab, und weil die App nicht wissen kann, welchen Eintrag du dort gewählt hast, aktiviert sie nichts von der Headset-Maschinerie: kein Panel, keine Bildschirmtastatur, keinen Bildschirm für den Rennaufbau. Das ist der Modus für Motion-Rigs, und er hat weiter unten seinen eigenen Abschnitt.

**Lass die App offen und nicht minimiert.** Was du im Headset siehst, ist eine Live-Kopie des App-Fensters. Schließt du die App bei laufendem Spiel, wird das Panel bewusst eingezogen, statt als eingefrorenes Foto über deinem Rennen hängen zu bleiben.

**Und dann lies das Protokoll.** **Einstellungen** → **Support** → **Log ansehen** (Einstellungen → Support → Protokoll ansehen) enthält für jeden Grund, aus dem das Panel nicht gestartet ist, eine eigene Zeile: Der Schalter stand in deinen Einstellungen aus, auf diesem PC gibt es keine SteamVR-Runtime, die Runtime ist eine, an die es sich nicht hängen kann, oder das Panel im Spiel hat übernommen. Vier Ursachen, die aus dem Headset heraus identisch aussehen, einzeln benannt. Lies das, bevor du anfängst, Runtimes zu tauschen.

## Quest 3: Der Runtime-Knopf entscheidet nicht, welches Panel du bekommst

Hinter dem einen Schalter stecken zwei Panels. Das eine zeichnet die App über SteamVR. Das andere zeichnet der Mod im Spiel, und das bekommst du, wenn das Spiel über den nativen Meta-/Oculus-Weg läuft. Du wählst nicht zwischen ihnen, und im Headset sehen sie gleich aus: gleicher Schalter, gleiche Bestätigungstaste, gleiches Bild.

Welches du bekommst, entscheidet sich daran, was das Spiel tatsächlich geladen hat, nicht am gedrückten Knopf. Auf einer Quest 3 fällt das ins Gewicht, weil derselbe Knopf je nach Anbindung des Headsets in beide Richtungen führt: Über Link lädt das Spiel üblicherweise den nativen Weg, dasselbe Headset über Steam Link oder Virtual Desktop läuft dagegen über SteamVR. Deshalb fragt die App das Spiel, statt dem Knopf zu vertrauen, und wenn das Panel im Spiel lebt, fährt das SteamVR-Panel herunter, statt mit ihm um denselben Platz zu streiten.

Was der Runtime-Knopf wirklich entscheidet, ist, wie Steam das Spiel startet. **SteamVR**, mit dem Hinweis *Any headset — recommended*, verlangt von Steam den SteamVR-Starteintrag des Spiels. **Oculus VR**, mit dem Hinweis *Natives Meta/Oculus (Link) — geringere Latenz*, verlangt den Oculus-Eintrag. Beide tragen die Markierung **Experimentell**. Wenn das Symptom also ist, dass das Spiel überhaupt nicht im VR hochkommt – und nicht, dass in einer laufenden VR-Sitzung das Panel fehlt –, dann ist genau diese Zuordnung das, was du ändern solltest: Starte mit der anderen Option neu und sieh, welchen Eintrag dein Übertragungsweg akzeptiert.

Es gibt ein Erkennungsmerkmal dafür, bei welchem Panel du gelandet bist. Drücke mit aufgesetztem Headset **−** und **+** bei **Panelgröße** oder **Abstand**. Bewegt sich das Panel, während du zusiehst, bist du beim SteamVR-Panel. Passiert nichts, bist du bei dem Panel, das der Mod im Spiel zeichnet, wo diese beiden Werte noch nicht angeschlossen sind. Der Schalter und die **VR-Bestätigungstaste** funktionieren bei beiden.

## OpenComposite

OpenComposite funktioniert, mit der Tafel der App in deinem Headset. Spielst du darüber (mit VDXR von Virtual Desktop, PimaxXR, WMR oder Metas OpenXR), erkennt der Mod das selbst: Wähle wie gewohnt **SteamVR** oder **Oculus VR**, und das Spiel startet direkt in OpenComposite, ohne SteamVR zu öffnen. In den Menüs ist die App eine Tafel vor dir, wie im Oculus-Modus: Ziel mit dem Kopf und bestätige mit deiner Taste.

Version 0.8.1 konnte dazu führen, dass AMS2 einen OpenComposite-Fehler zeigte und sich schloss, sobald es VR lud. 0.8.2 hat das behoben, also aktualisiere, wenn du auf 0.8.1 bist.

## Ruckeln über Virtual Desktop und SteamVR

VR über Virtual Desktop und SteamVR kann mit oder ohne Mod ruckeln. Quest Link im Modus **Oculus VR** oder OpenComposite mit VDXR, das SteamVR überspringt, laufen auf dem Rechner, auf dem das beobachtet wurde, flüssig.

## Motion-Rigs und der OpenXR-Modus von AMS2

Werkzeuge zur Bewegungskompensation klinken sich in den OpenXR-Modus des Spiels ein. Weder **SteamVR** noch **Oculus VR** startet diesen Modus – sie verlangen von Steam den SteamVR- bzw. den Oculus-Eintrag –, und genau deshalb geht ein Rig, das einwandfrei kompensiert, wenn du Automobilista 2 aus deiner Steam-Bibliothek startest, in dem Moment aus, in dem du es aus der App heraus startest. Blockiert wird nichts. Das Spiel läuft in einem anderen Modus als dem, den dein Werkzeug beobachtet.

Der Weg dahin ist **VR-Runtime** → **In Steam wählen**, mit dem Hinweis *Opens Steam's launch picker — OpenXR, motion rigs, OpenComposite*. Drücke **Spielen**, Steam zeigt dir dasselbe Startfenster wie aus der Bibliothek, du wählst den OpenXR-Eintrag, und dein Rig arbeitet wie immer. Die App legt weiterhin zuerst ihre Datei ab und verbindet sich danach, die Karriereseite ist also nicht betroffen.

Zwei Dinge kommen mit dieser Wahl. Die App aktiviert aus dem oben genannten Grund nichts in deinem Headset. Und **Spielen** wartet jetzt auf dich: Das Fenster von Steam ist offen, die App zählt mit, und wenn du das Auswahlfenster lange genug unbeantwortet lässt, bekommst du **AMS2 ist nicht rechtzeitig gestartet.** Diese Meldung ist nicht das Ende des Versuchs – beantworte das Fenster, und wenn das Spiel schließlich hochkommt, verbindet sich die App von selbst.

Es gibt keinen Weg, das Spiel selbst zu starten und sich nachträglich anzuhängen, weder im VR noch am Monitor. Die App muss diejenige sein, die es startet.

## Ein Rennen, das halb geschrieben herauskommt

Das ist der Fall, der aussieht wie ein sich danebenbenehmender Mod, und fast immer ist es ein Fenster.

Dein Rennen wird in das eigene Custom Race von Automobilista 2 geschrieben, indem der Mod durch die Menüs des Spiels läuft, und diese synthetischen Klicks werden nur ausgelöst, solange das Desktop-Fenster des Spiels im Vordergrund ist. Der Mod holt dieses Fenster selbst nach vorn und wartet rund fünf Sekunden darauf, dass der Fokus sitzt, bevor er ohnehin weitermacht. Im VR ist dieser Schritt anfällig, weil das Desktop-Spiegelfenster genau das Fenster ist, das niemand ansieht: Es liegt hinter der App, ist minimiert, oder du klickst währenddessen etwas anderes an. Klicks, die anderswo landen, gehen verloren, und das Rennen wird aus dem gebaut, was das Menü gerade zeigte.

**Mit OpenXR wird es schlimmer, und das lohnt sich zu verstehen.** Die Anzeigeeinstellung, die der Einrichtungsassistent prüft und korrigiert, ist die für das Desktop-Fenster des Spiels, und es ist die einzige, die die App anfasst. Ein VR-Start – **SteamVR**, **Oculus VR** oder OpenXR über das Auswahlfenster – baut sein Fenster aus den VR-Anzeigeeinstellungen des Spiels, die die App weder liest noch schreibt. Ein grünes **Anzeigeanforderung** im Assistenten verspricht also nichts über das Fenster, das ein VR-Start erzeugt, und ein Spiegelfenster, das nie richtig gezeichnet wird, ist genau die Bedingung, unter der die Schreibvorgänge halb hängen bleiben.

Das Ergebnis siehst du, bevor du dich darauf festlegst. Das Panel zeigt **Setting up your race…** mit der Liste dessen, was gerade hineingeschrieben wird, danach ein Urteil:

- **ALL SET** – *Your race is configured. Some of it will not show here until the race loads, so do not worry if something looks wrong: leave it and hit Start.* Dein Rennen steht; manches wird erst sichtbar, wenn es lädt, also nichts korrigieren und starten.
- **CHECK THE SETUP**, in Gelb – *We could not apply everything. Check this before hitting Start:* – gefolgt von den Gruppen, die es nicht geschafft haben, benannt wie in der Aufbauliste: **RACE**, **Rivalen**, **KI-Schwierigkeit**, **Wetter**, **Startzeit**, **START**, **Boxenregeln**, **PRACTICE / QUALI**, **CAR**, **TRACK**.

Stehen **CAR** oder **TRACK** in dieser Zeile, ist das gebaute Rennen nicht das, was dein Kalender sagt. Geh zurück, statt es zu starten.

Also, bevor du **Rennen** drückst: Lass das Desktop-Fenster von Automobilista 2 sichtbar und im Vordergrund, und lass danach die Finger davon. Der gelbe Hinweis, der währenddessen läuft, sagt beides, und im VR sagt er noch ein Drittes: *Berühre weder Maus noch Tastatur noch Lenkrad, bis ALLES BEREIT auf dem Bildschirm steht. Ein Klick von dir landet im selben Menü und macht rückgängig, was wir gerade geschrieben haben.*, *Auch kein Alt+Tab von Hand. Die App tritt von selbst zur Seite und kommt zurück, wenn das Rennen vorbei ist.* und *Lass deinen Blick im Headset nicht auf einem Punkt ruhen: Automobilista 2 löst den Zeiger dort aus, wohin du schaust, wenn du lange genug stillhältst, und das zählt als Klick auf das, was darunterliegt.* Kurz: Maus, Tastatur und Lenkrad in Ruhe lassen, bis **ALL SET** auf dem Bildschirm steht, nicht von Hand mit Alt+Tab wechseln und den Blick in Bewegung halten.

Der letzte Punkt ist der Blickzeiger des Spiels selbst, eine Einstellung in dessen VR-Optionen und nichts von uns – und er ist der Grund, warum ein Rennen von jemandem zunichtegemacht werden kann, der überhaupt nichts angefasst hat.

Hast du den Hinweis mit **Nicht mehr anzeigen** weggeklickt, holt ihn **Einstellungen** → **App-Einstellungen** → **Erinnerung vor dem Rennen** zurück.

## Der Zeiger, der aus dem Spielfenster rutscht

Das Symptom ist unverwechselbar: Du klickst in Automobilista 2 hinein, und ein paar Sekunden später springt der Fokus und dein Zeiger ist wieder außerhalb des Spielfensters.

Das ist ein Spiel, das nicht im randlosen Fenster läuft. Es ist eine Anforderung fürs Spielen am Monitor und keine VR-Sache – die App legt sich im Verwaltungsmodus über das Spielfenster und gibt den Fokus zurück, wenn ein Rennen startet, und beides funktioniert nicht bei einem Fenster, das dem Spiel exklusiv gehört. VR-Spieler trifft es aus dem Grund im Abschnitt oben trotzdem häufiger: Die Prüfung des Assistenten hat immer nur die Desktop-Fensterseite angesehen, und ein VR-Start liest diese Einstellung nicht.

Diese Prüfung läuft außerdem einmal, im Assistenten, und danach nie wieder. Wechselst du Monate später zurück auf Vollbild, sagt dir das niemand; du merkst es am Zeiger. [Erforderliche AMS2-Einstellungen](DE-Required-AMS2-Settings) hat die Seite des Assistenten dazu, samt **Für mich beheben** und **Erneut prüfen**.

## Shared Memory, aus dem Headset heraus gelesen

Die Warnung, die im VR am meisten zählt, ist die, die das ganze Rennen sinnlos macht. Auf dem Panel, in Gelb, bevor du auf Start drückst: **SHARED MEMORY OFF** – *This race will NOT be scored: the mod cannot see it start or finish.* – mit der Lösung darunter: *AMS2 > Options > System > Shared Memory = "Project CARS 2", then restart the game*.

Sie sticht auf diesem Bildschirm **CHECK THE SETUP** aus, weil sie die einzige ist, die sich nicht retten lässt. Du kannst ein Rennen mit der falschen Boxenregel fahren und das Ergebnis trotzdem einstreichen; ein Rennen, das der Mod nie gesehen hat, existiert nicht. Der Neustart gehört zur Einstellung dazu – das Spiel öffnet diesen Kanal nur beim Start.

## Wenn das Panel verschwindet, und wann das richtig ist

Drei der Arten, auf die das Panel verschwindet, sind keine Fehler.

Während du fährst, erscheint es nie, und nichts hebelt das aus – weder die Bestätigungstaste noch der Controller. Sobald dein Rennen gestartet ist und bis du wieder im Hauptmenü des Spiels bist, hält die Automatik es zurückgezogen, auch in den Menüs des Spiels während der Veranstaltung, denn das ist immer noch dein Rennen. Die Bestätigungstaste holt es dort aber hervor, wenn du willst – das ist die Headset-Fassung von Alt+Tab.

Es tritt ein paar Sekunden nach dem fertigen Aufbau deines Rennens zur Seite und sagt dabei Bescheid: **Rennen gestartet** – *Fahr in Automobilista 2. Dieses Panel tritt jetzt zur Seite und kommt von selbst mit deinem Ergebnis zurück, sobald das Rennen ausgewertet ist.* –, danach **Warte auf das Ende des Rennens…** und ein **Zurück**-Knopf. Ist das Rennen abgerechnet, kommt es von selbst zurück.

Und es tritt nach rund vierzig Sekunden auch dann zur Seite, wenn der Aufbau nie bestätigt wird – ein abgebrochener Versuch oder ein Spiel, das nie geantwortet hat. Auch das ist Absicht: Ein Panel, das über dem **Start**-Knopf parkt, den du nie erreichst, wäre schlimmer als gar kein Panel.

## Die Zahl in der Ecke der Tafel

Die Tafel ist eine Kopie des App-Fensters, also kommt die obere Leiste mit. Unter deinem Namen zeigt die Ecke **RATING** mit einer vierstelligen Zahl, das ist dein Rating. Die Reputationspunkte sind eine eigene Zahl, in den **Ergebnissen** als **REP**.

## Wenn etwas nicht stimmt

- **„Die App sagt Connected, aber in meinem Headset ist nichts"** – Verbindung und Panel sind zwei verschiedene Dinge. Prüfe, ob du **Spielen** mit **Spielstart-Modus** auf **VR** gedrückt hast, ob **VR-Overlay-Panel** auf **An** steht und ob **VR-Runtime** auf **SteamVR** oder **Oculus VR** steht statt auf **In Steam wählen**. Danach **Einstellungen** → **Support** → **Log ansehen**, wo der Grund benannt wird.
- **„Ich habe das Panel bei laufendem Spiel eingeschaltet und nichts ist passiert"** – es wird beim Start gelesen. Ebenso die **VR-Bestätigungstaste**. Starte neu über **Spielen**.
- **„Quest 3: Am Kabel geht es, drahtlos nicht"** – oder umgekehrt. Der Runtime-Knopf entscheidet nur, wie Steam das Spiel startet; welches Panel du bekommst, entscheidet, was das Spiel geladen hat, und Link und Steam Link laden nicht dasselbe. Beides ist abgedeckt, fang also mit dem Protokoll an und nicht damit, den Knopf zu wechseln.
- **„Ich habe SteamVR gewählt, aber das Spiel ging nie im VR auf"** – das ist der Starteintrag, nicht das Panel. Starte mit **Oculus VR** neu und sieh, welchen Eintrag dein Übertragungsweg akzeptiert.
- **„Panel size und Distance tun nichts"** – sie bewegen nur das SteamVR-Panel, und zwar sichtbar, während du zusiehst. Bewegt sich nichts, bist du bei dem Panel, das der Mod im Spiel zeichnet, wo die beiden noch nicht angeschlossen sind.
- **„Nichts im Headset, und ich nutze OpenComposite"** - es sollte funktionieren; prüf, dass du die neueste Version hast und dass **VR-Overlay-Panel** auf **An** steht.
- **„Mein Motion-Rig kompensiert beim Start aus Steam, aber nicht aus der App"** – dein Werkzeug beobachtet den OpenXR-Modus, und keine der beiden VR-Runtime-Optionen startet ihn. Nimm **VR-Runtime** → **In Steam wählen** und wähle im Fenster von Steam den OpenXR-Eintrag. In diesem Modus kommt nichts ins Headset.
- **„Play sagte AMS2 didn't start in time, und Steam hatte ein Fenster offen"** – dieses Fenster ist das Startfenster von Steam und wartet auf eine Antwort. Die App kann sie nicht geben, und sie hört nach der Meldung weiter zu.
- **„CHECK THE SETUP, und Auto oder Strecke stimmen nicht"** – das Desktop-Fenster des Spiels war während des Aufbaus nicht im Vordergrund, oder es wurde dabei etwas angeklickt. Geh zurück, statt dieses Rennen zu starten, hol das Fenster von Automobilista 2 nach vorn und starte erneut.
- **„Ich habe im Assistenten den randlosen Modus gesetzt und Rennen kommen im VR trotzdem halb angewendet heraus"** – der Assistent liest die Anzeigeeinstellung des Desktop-Fensters. Ein VR-Start baut sein Fenster aus den VR-Anzeigeeinstellungen des Spiels, die die App nicht anfasst.
- **„Die Maus rutscht nach ein paar Sekunden aus dem Spielfenster"** – Automobilista 2 läuft nicht im randlosen Fenster. Die Prüfung des Assistenten läuft einmal und deckt nur die Desktop-Seite ab, ein grüner Haken von vor Monaten beweist also nichts.
- **„Ich habe nichts geklickt, und das Rennen war trotzdem falsch"** - ist **AMS2-Blickklick** an, löst der spieleigene Blickzeiger dort aus, wo du hinschaust. Standardmäßig ist er aus.
- **„Das Rennen wurde nicht gezählt"** – das Panel hätte vor dem Start **SHARED MEMORY OFF** gezeigt. Setze die Einstellung in den Optionen des Spiels und starte das Spiel einmal neu.
- **„Das Panel verschwand in dem Moment, in dem das Rennen startete"** – korrektes Verhalten. Es kommt von selbst mit deinem Ergebnis zurück. Um es während des Wochenendes zu sehen, drücke deine Bestätigungstaste.
- **„Das Panel zeigt ein eingefrorenes Bild der App"** – es ist eine Live-Kopie des App-Fensters, prüfe also, ob die App noch offen und nicht minimiert ist.
## Siehe auch

- [Im VR spielen](DE-Playing-In-VR)
- [Ohne Maus navigieren](DE-Navigating-Without-A-Mouse)
- [Erforderliche AMS2-Einstellungen](DE-Required-AMS2-Settings)
- [Die Verbindung mit AMS2](DE-Linking-With-AMS2)
- [Settings](DE-Settings)
- [Der Vorstartbildschirm](DE-Pre-Race)
- [Bekannte Grenzen](DE-Known-Limitations)
- [Fehlersuche](DE-Troubleshooting)
- [Einen Fehler melden](DE-Reporting-A-Bug)

---

[English](VR-Troubleshooting) · [Español](ES-VR-Troubleshooting) · [Português](PT-VR-Troubleshooting) · [Italiano](IT-VR-Troubleshooting) · **Deutsch** · [Français](FR-VR-Troubleshooting) · [Русский](RU-VR-Troubleshooting) · [한국어](KO-VR-Troubleshooting)

_Zero to Apex 0.8.3 - page reviewed 2026-12-22._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
