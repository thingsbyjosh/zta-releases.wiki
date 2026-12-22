# Im VR spielen

Dieselbe Karriere, nur aus dem Headset heraus: Die App schwebt als Panel vor dir, du klickst sie mit dem Blick oder mit dem Controller an, und sobald du fährst, tritt sie zur Seite.

## Der Schalter, der dich ins VR bringt, heißt nicht VR overlay panel

Diese beiden werden ständig verwechselt. Deshalb fangen wir hier an.

**Spielstart-Modus** (der Startmodus für das Spiel) ist der Schalter, der dich ins VR bringt. Stell ihn auf **VR**, und **Spielen** startet Automobilista 2 in der virtuellen Realität. Bleibt er auf **Flat**, öffnet das Spiel auf dem Monitor, egal was du sonst umstellst.

**VR-Overlay-Panel** (das schwebende Panel mit der App im Headset) entscheidet genau eine Sache: ob die App im Headset gezeichnet wird. Schalte es aus, und das Spiel läuft weiterhin genauso im VR – die App bleibt dann auf dem Monitor, und du hebst das Headset an, wenn du sie brauchst. Karriere, Startfelder und Ergebnisse sind in beiden Fällen identisch. Der Schalter beschreibt sich selbst: *Zeigt ein schwebendes Panel mit der App im Headset, wenn du in VR spielst, mit einem Zeiger zum Anklicken. Funktioniert bei SteamVR und Oculus gleich. Es fährt in den Menüs aus und zieht sich beim Fahren zurück. Wirkt ab dem nächsten Spielstart.* Also: Das Panel klappt in den Menüs aus, zieht sich während der Fahrt zurück und wirkt erst ab dem nächsten Start des Spiels.

Beide sitzen auf dem **Spielen**-Bildschirm unter dem Knopf. Die Zeile **Spielstart-Modus** bietet **Flat** und **VR**; ein Druck auf **VR** klappt darunter einen Block auf, mit der Runtime, dem Panel-Schalter, seiner Größe, seiner Entfernung und seiner Bestätigungstaste. Unter **Einstellungen** → **App-Einstellungen** (Einstellungen → App-Einstellungen) steht ebenfalls eine Zeile **Spielstart-Modus**, dort aber als vier schlichte Knöpfe – **Flat**, **SteamVR**, **Oculus VR**, **In Steam wählen** – und ohne alles, was mit dem Panel zu tun hat. Das Panel und seine Einstellungen gibt es nur neben **Spielen**.

## Die Runtime wählen

Ist **VR** ausgewählt, bietet **VR-Runtime** drei Möglichkeiten, jede mit ihrer eigenen Zeile:

| Option | Was die App dazu sagt |
|---|---|
| **SteamVR** | **Any headset — recommended**, markiert als **Experimentell** |
| **Oculus VR** | **Natives Meta/Oculus (Link) — geringere Latenz**, markiert als **Experimentell** |
| **In Steam wählen** | **Opens Steam's launch picker — OpenXR, motion rigs, OpenComposite** |

Spielst du über OpenComposite (mit VDXR von Virtual Desktop, PimaxXR, WMR oder Metas OpenXR), erkennt der Mod das selbst: Wähle wie gewohnt **SteamVR** oder **Oculus VR**, das Spiel startet direkt in OpenComposite, und die Tafel ist in deinem Headset.

Diese Wahl sagt Steam, wie es das Spiel starten soll. Sie legt aber nicht vollständig fest, über welchen Pfad das Spiel danach rendert: Auf einer Quest können eine Kabel- und eine Funkverbindung aus derselben Option heraus auf verschiedenen Pfaden landen. Das ist kein Problem. Es gibt zwei Fassungen des Headset-Panels, eine je Pfad, und die App übergibt an diejenige, die deine Sitzung tatsächlich benutzt. Im Headset kannst du sie nicht auseinanderhalten – und du sollst es auch gar nicht müssen.

**In Steam wählen** ist die Ausnahme, die man kennen sollte. Diese Option gibt die Entscheidung an das Startfenster von Steam ab, und das ist der einzige Weg zum OpenXR-Einstieg von AMS2 – den brauchen Kompensationswerkzeuge für Motion-Rigs. Weil die App nicht wissen kann, was du in diesem Fenster angeklickt hast, aktiviert sie für diesen Modus nichts im Headset: kein Panel, keine Bildschirmtastatur, keinen Bildschirm für den Rennstart. Außerdem kann **Spielen** dabei auf **AMS2 ist nicht rechtzeitig gestartet.** stehen bleiben, während das Auswahlfenster von Steam auf eine Antwort wartet, die niemand gegeben hat. Beantworte das Fenster, und die App verbindet sich trotzdem.

## Verbunden zu sein und ein Panel zu haben, sind zwei verschiedene Dinge

**Verbunden** auf dem **Spielen**-Bildschirm heißt, dass App und Spiel sich gefunden haben. Über das Headset sagt es nichts aus – **Verbunden** bei leerem Headset ist also kein Widerspruch.

Das Panel startet, wenn du **Spielen** drückst, nicht wenn du die App öffnest. Das ist Absicht: Öffnest du die App, bevor du das Headset aufsetzt, findet sie kein Headset, scheitert einmal und lässt dich für den Rest der Sitzung ohne Panel stehen. Die Reihenfolge, die funktioniert, ist deshalb die natürliche – erst **Spielen** drücken, dann das Headset aufsetzen, während AMS2 lädt. Die Suche läuft rund zwei Minuten weiter.

Erscheint es trotzdem nie, nennt **Einstellungen** → **Support** → **Log ansehen** (Einstellungen → Support → Protokoll ansehen) den Grund in klaren Worten, statt dich zwischen Ursachen raten zu lassen, die aus dem Headset heraus alle gleich aussehen: Der Panel-Schalter stand aus, auf diesem PC gibt es kein SteamVR, die Runtime ist eine, an die es sich nicht hängen kann, oder das Panel im Spiel hat übernommen.

## Panelgröße, Entfernung und die Taste, die klickt

Unter dem Panel-Schalter stehen **Panelgröße** und **Abstand** (Entfernung) in Metern, mit einem **−** und einem **+**. Sie beginnen bei **2,8 m** Breite und **1,50 m** Abstand, und die Knöpfe werden an den Enden grau: von 1,2 m bis 5,0 m Breite, von 0,75 m bis 4,00 m Abstand. Mit aufgesetztem Headset kannst du zusehen, wie sich das Panel verändert, denn diese beiden Werte greifen sofort und nicht erst beim nächsten Start. Sie bewegen die SteamVR-Fassung des Panels; bei der Fassung, die der Mod im Spiel zeichnet, sind sie noch nicht angeschlossen.

**VR-Bestätigungstaste** ist die Taste, die als Klick wirkt, egal ob du mit dem Blick oder mit einem Controller zielst. Sie beginnt als **M**. Du kannst auch mit einer Taste an Lenkrad, Buttonbox oder Pad bestätigen, die neben der Tastaturtaste funktioniert. Drück **Ändern**, der Knopf wird zu **Drück eine Taste…**, und die nächste gedrückte Taste wird es. Wählst du eine, die auch Automobilista 2 nutzt (Enter, Leertaste, Esc, Rücktaste), erscheint daneben eine Warnung: **{key} bestätigt auch in AMS2. Ein Druck wird vermutlich noch etwas anderes als den Klick auslösen.** Nichts wird gesperrt, aber ein Druck tut dann zwei Dinge auf einmal, und man landet in den Options des Spiels und wundert sich. Diese Einstellung wirkt beim nächsten Spielstart.

## Wann das Panel erscheint – und wann nicht

Du musst es nicht verwalten. Es klappt in den Menüs des Spiels aus und zieht sich zurück, während du fährst.

Solange du wirklich auf der Strecke bist, erscheint es nie, und nichts holt es zurück – weder die Taste noch der Controller. Das ist eine harte Regel und kein Versäumnis: Ein Bildschirm, der bei 200 km/h vor dir hängt, ist kein Feature.

Dazwischen gibt es einen Sonderfall. Sobald eines unserer Rennwochenenden geöffnet ist – du stehst in der Box, in der Garage, liest Qualifyingzeiten –, sind das zwar die Menüs des Spiels, das Panel bleibt aber bewusst weg, weil die App auch beim Spielen am Monitor diese ganze Strecke über minimiert ist. **Einfg** holt es dort hervor und blendet es wieder aus, und beim SteamVR-Panel tut der Menüknopf am Controller dasselbe. Denk daran wie an ein Alt+Tab fürs Headset: Es funktioniert in den Menüs, es hebelt die Regel für die Strecke nie aus, und es gibt die Kontrolle an die Automatik zurück, sobald sich der Zusammenhang ändert.

Nach dem Rennen kommt das Panel von selbst mit deinem Ergebnis zurück. Du musst es nicht rufen.

Es verschwindet außerdem endgültig, wenn du die App schließt, denn was du siehst, ist eine Live-Kopie des App-Fensters. Ist die App weg, gibt es nichts mehr zu kopieren, und das Panel wird eingezogen, statt als eingefrorenes Foto über deinem Spiel hängen zu bleiben.

Als Kopie dieses Fensters kommt die obere Leiste mit. Unter deinem Namen zeigt die Ecke **RATING** mit einer vierstelligen Zahl, das ist dein Rating. Die Reputationspunkte sind eine eigene Zahl, in den **Ergebnissen** als **REP**.

## Zielen, klicken, tippen

Es gibt zwei Arten zu zielen, und du wählst nicht zwischen ihnen. Bewegst du einen Controller, übernimmt sein Laser, wobei SteamVR den Strahl und seinen Punkt für dich zeichnet. Lässt du die Controller einen Moment liegen – was genau dann passiert, wenn beide Hände am Lenkrad sind –, geht das Zielen auf deinen Blick über: Ein weißer Ring markiert, wohin du schaust, und er füllt sich in dem Moment, in dem die Bestätigungstaste registriert wird. So erkennst du einen Klick, der rausging, von einem, der es nicht tat.

So oder so ist die Bestätigungstaste das, was klickt. Der Trigger allein reicht beim SteamVR-Panel nicht, weil dort das Spiel den Eingabefokus hält; die Taste funktioniert bei beiden Fassungen, und deshalb gibt es nur eine Geste zu lernen.

Lange Bildschirme scrollen auf drei Arten. Der Stick eines Controllers scrollt die Liste, auf die du zeigst; die Scrollleiste selbst lässt sich greifen: draufzeigen, Klick halten und bewegen; und zwei Pfeile sitzen am rechten Rand der App, erscheinen nur, wenn es etwas zu scrollen gibt, und werden an den Enden abgedunkelt. Im Blickmodus kannst du scrollen, indem du einen davon ansiehst. Aufklappmenüs, etwa die Datumsfelder beim Erstellen eines Fahrers, öffnen sich im Fenster mit großen Zeilen, damit du sie mit einem Laser triffst.

Klickst du ein Textfeld an, öffnet sich unten eine **Bildschirmtastatur**: Buchstaben, Ziffern, **⇧** für einen einzelnen Großbuchstaben, **⌫** sowie **Leertaste**, **löschen** und **fertig**. Das Feld, in das gerade getippt wird, ist farbig umrandet, denn mit der App im Hintergrund gibt es keinen blinkenden Cursor, der dir zeigt, wo die Buchstaben landen. Es gibt kein Ñ, keine Akzente und keine Umlaute, und zwar mit Absicht – weniger Tasten heißt weniger Gelegenheiten, mit den Augen danebenzuliegen. Nimm sie für deinen Fahrernamen, deinen Teamnamen, einen Profilnamen oder das Suchfeld bei den Lackierungen.

## Ein Rennen mit aufgesetztem Headset starten

Die Reihenfolge ist immer dieselbe, und wer sie kennt, fasst nichts an, was er nicht anfassen sollte.

Zuerst der gelbe Hinweis **Kurz die Hände weg**: *Wir gehen jetzt durch die Menüs von Automobilista 2 und schreiben dein Rennen in Custom Race. Solange das läuft, kann das Spiel unsere Klicks nicht von deinen unterscheiden – gib uns ein paar Sekunden.* Im VR nennt der Hinweis drei Punkte statt zwei – *Don't touch the mouse, keyboard or wheel until you see ALL SET on screen*, *Don't Alt+Tab by hand either*, und den, der nur im Headset zählt: *Lass deinen Blick im Headset nicht auf einem Punkt ruhen: Automobilista 2 löst den Zeiger dort aus, wohin du schaust, wenn du lange genug stillhältst, und das zählt als Klick auf das, was darunterliegt.* Also: Halte den Blick in Bewegung, denn Automobilista 2 löst den Zeiger dort aus, wo du lange genug hinschaust.

Dieser Bildschirm blockiert nichts. Er zählt auf seinem eigenen Knopf herunter – **Continue · 5** – und gibt von selbst frei, ob du ihn drückst oder nicht. **Nicht mehr anzeigen** blendet ihn dauerhaft aus, und **Einstellungen** → **App-Einstellungen** → **Erinnerung vor dem Rennen** holt ihn zurück.

Dann wird das Panel undurchsichtig, mit **Setting up your race…**, einem Ladekreis, der Zeile *Don't change the settings we've configured for this race.* und der vollständigen Liste dessen, was gerade geschrieben wird: **RACE**, **Rivalen**, **KI-Schwierigkeit**, **Wetter**, **Startzeit**, **START**, **Boxenregeln**, **PRACTICE / QUALI**, **CAR** und **TRACK**. Alles, was der Mod nicht erzwingt, steht als **Nicht erzwungen**, alles, was du in **Einstellungen** entschieden hast, als **Your setup**. Beim Spielen am Monitor wird das Spielfenster von genau diesem Bildschirm verdeckt; im Headset erreicht dich diese Abdeckung nicht, also verdeckt stattdessen das Panel.

Danach das Urteil, in einer von drei Formen:

- **ALL SET** – *Your race is configured. Some of it will not show here until the race loads, so do not worry if something looks wrong: leave it and hit Start.* Dein Rennen steht. Manches wird erst sichtbar, wenn das Rennen lädt – nichts korrigieren, einfach starten.
- **CHECK THE SETUP** – *We could not apply everything. Check this before hitting Start:*, gefolgt von den Gruppen, die nicht angekommen sind. Stehen **CAR** oder **TRACK** in dieser Zeile, ist das aufgebaute Rennen nicht das, was dein Kalender sagt, und es lohnt sich, zurückzugehen.
- **SHARED MEMORY OFF** – *This race will NOT be scored: the mod cannot see it start or finish.* Dieses Rennen wird nicht gewertet. Die Lösung steht darunter: *AMS2 > Options > System > Shared Memory = "Project CARS 2", then restart the game*. Dieses Urteil schlägt die beiden anderen, weil es das ganze Rennen sinnlos macht.

Ein paar Sekunden später tritt das Panel von selbst zur Seite und lässt dich auf Automobilista 2 blicken, mit **Rennen gestartet** – *Fahr in Automobilista 2. Dieses Panel tritt jetzt zur Seite und kommt von selbst mit deinem Ergebnis zurück, sobald das Rennen ausgewertet ist.* –, danach **Warte auf das Ende des Rennens…** und ein **Zurück**-Knopf, falls du es dir vor der Fahrt anders überlegst. Nimmst du **Zurück**, entscheidet das Panel wieder selbst über sich.

Wird der Aufbau nie bestätigt – der Versuch wurde abgebrochen, oder das Spiel hat nie geantwortet –, tritt das Panel nach rund vierzig Sekunden trotzdem zur Seite, statt über dem **Start**-Knopf sitzen zu bleiben, an den du dann nie herankämst.

## Warum die App nicht mehr nach vorn springt

**Automatischer Fokuswechsel** (der automatische Fensterwechsel) holt normalerweise Automobilista 2 nach vorn, wenn ein Rennen startet, und die App zurück, wenn es endet. Mit eingeschaltetem Headset-Panel wird das bewusst unterdrückt: Dem Spiel im VR den Fokus zu entziehen, kann das Laden ins Stocken bringen, und du hast das Panel ohnehin vor dir, also gibt es nichts, wohin gewechselt werden müsste. Das Panel ersetzt den Wechsel.

Wenn du also im VR bist, das Panel an ist und du dich trotzdem am Desktop mit Alt+Tab wiederfindest, entscheide dich für eines von beiden:

- Benutze das Panel. **Einfg** klappt es in den Menüs aus und wieder ein, und mit deinem Ergebnis kommt es von allein zurück. Den Desktop solltest du gar nicht brauchen.
- Oder stell **VR-Overlay-Panel** auf **Aus**. Dann verhält sich ein VR-Start genau wie ein Start am Monitor: Die App kommt nach vorn, sobald das Spiel sein Menü erreicht, in dem Fenstermodus, in dem du sie verlassen hast, und tritt zur Seite, wenn ein Rennen startet. Dafür muss **Einstellungen** → **App-Einstellungen** → **Automatischer Fokuswechsel** auf **Automatisch** stehen, was der Auslieferungszustand ist.

Mehr Zustände gibt es nicht. Es gibt keine Kombination, in der das Panel an ist und das Desktop-Fenster zusätzlich Reise nach Jerusalem spielt.

## Das Spiel ohne die App im VR starten

Für eine Karriere geht das nicht. Die Overlay-Datei des Mods liegt nur in deinem Spielordner, solange die App offen ist, und Automobilista 2 liest sie beim Start – ein Spielstart über Steam, eine Verknüpfung oder den Spielordner gibt dir also schlichtes AMS2 im VR: keine Karriere, keine Startfelder von dir, kein aufgezeichnetes Ergebnis. Es gibt keine Einstellung, die daran etwas ändert, und keinen Weg, sich nachträglich anzuhängen.

Was du wählen kannst, ist die Art des Starts. **In Steam wählen** gibt dir das Startfenster von Steam, sodass du den Einstiegspunkt selbst wählst, während die App weiterhin zuerst ihre Datei ablegt und sich danach verbindet. Das ist der unterstützte Weg zum OpenXR-Modus von AMS2.

## Wenn etwas nicht stimmt

- **„Die App sagt Connected, aber im Headset ist nichts zu sehen"** – **Verbunden** heißt nur, dass App und Spiel sich gefunden haben; über das Panel sagt es nichts. Drücke **Spielen** und setze das Headset auf, während AMS2 lädt, denn das Panel kommt mit dem Spiel und sucht rund zwei Minuten lang weiter. Erscheint es nie, nennt **Einstellungen** → **Support** → **Log ansehen** den Grund.
- **„Ich habe VR overlay panel eingeschaltet und das Spiel startete trotzdem am Monitor"** – dieser Schalter startet gar nichts. **Spielstart-Modus** muss auf **VR** stehen.
- **„Ich habe das Panel bei laufendem Spiel eingeschaltet und nichts ist passiert"** – es wird beim Start gelesen. Ebenso die **VR-Bestätigungstaste**. Starte neu über **Spielen**.
- **„Ich habe Oculus VR gewählt, aber es scheint über SteamVR zu laufen"** – die Option sagt Steam, wie es das Spiel starten soll; über welchen Pfad am Ende gerendert wird, hängt auch daran, wie dein Headset angebunden ist. Beide Pfade sind abgedeckt, das Panel funktioniert also so oder so.
- **„Das Panel ist weg und Einfg tut nichts"** – bist du auf der Strecke, ist das die Regel und nichts hebelt sie aus. In den Menüs eines noch geöffneten Rennwochenendes drücke **Einfg** erneut oder den Menüknopf am Controller; hilft beides nicht, war der Panel-Schalter für diesen Start aus.
- **„Panel size und Distance tun nichts"** – sie bewegen das SteamVR-Panel. Bei dem Panel, das der Mod im Spiel zeichnet, sind sie noch nicht angeschlossen.
- **„Das Panel zeigt ein Standbild und Klicks landen einen Schritt hinterher"** – das ist ein veraltetes Bild, nicht ein spinnender Zeiger. Prüfe, ob die App noch offen und nicht minimiert ist, und starte neu über **Spielen**; wiederholt es sich, melde es mit angehängtem Protokoll.
- **„Ich klicke ein Textfeld an und es erscheint keine Tastatur"** – die Bildschirmtastatur ist nur bei Starts über **SteamVR** und **Oculus VR** aktiv, nicht bei **In Steam wählen**. Prüfe auf dem **Spielen**-Bildschirm, was ausgewählt ist.
- **„Meine Bestätigungstaste öffnet etwas in AMS2"** – du hast eine Taste gewählt, die das Spiel ebenfalls benutzt, und die Warnung darunter sagt das mit Namen. Drücke **Ändern**, wähle einen Buchstaben, starte neu.
- **„Ich klicke ständig versehentlich Dinge, nur weil ich sie ansehe"** - das ist der eigene Blickzeiger von Automobilista 2. **AMS2-Blickklick** neben den VR-Einstellungen entscheidet, ob er das tut: Standardmäßig ist er aus und wird beim Spielstart angewendet.
- **„Ich hänge auf dem Hände-weg-Bildschirm fest"** – das ist ein Countdown, keine Sperre. Er gibt nach ein paar Sekunden von selbst frei, und **Fortfahren** überspringt ihn. Steht dort stattdessen **Setting up your race…**, ist das der nächste Bildschirm, und er löst sich mit einem Urteil auf; wird der Aufbau nie bestätigt, tritt das Panel nach rund vierzig Sekunden trotzdem zur Seite und lässt dich am Spiel.
- **„Das Panel warnt mich, dass Shared Memory aus ist"** – das Rennen wird überhaupt nicht gewertet. Bring das in Ordnung, bevor du auf Start drückst: **AMS2 > Options > System > Shared Memory = "Project CARS 2"**, dann das Spiel neu starten.
- **„Die App kommt im VR nie nach vorn und ich muss dauernd Alt+Tab drücken"** – das ist Absicht, solange das Headset-Panel an ist. Benutze das Panel, oder stell **VR-Overlay-Panel** auf **Aus**, um das Verhalten vom Monitor zurückzubekommen.
- **„Ich habe im VR aus Steam heraus gestartet und die App hat sich nie verbunden"** – die App muss das Spiel starten. Nimm **Spielen**, und **In Steam wählen**, wenn du den Einstiegspunkt selbst wählen willst.
## Siehe auch

- [Fehlersuche im VR](DE-VR-Troubleshooting)
- [Ohne Maus navigieren](DE-Navigating-Without-A-Mouse)
- [Die Verbindung mit AMS2](DE-Linking-With-AMS2)
- [Erforderliche AMS2-Einstellungen](DE-Required-AMS2-Settings)
- [Settings](DE-Settings)
- [Dein erstes Rennen, von Anfang bis Ende](DE-Your-First-Race-Start-To-Finish)
- [Glossar](DE-Glossary)
- [Fehlersuche](DE-Troubleshooting)

---

[English](Playing-In-VR) · [Español](ES-Playing-In-VR) · [Português](PT-Playing-In-VR) · [Italiano](IT-Playing-In-VR) · **Deutsch** · [Français](FR-Playing-In-VR) · [Русский](RU-Playing-In-VR) · [한국어](KO-Playing-In-VR)

_Zero to Apex 0.8.3 - page reviewed 2026-12-22._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
