# Aktualisieren und deinstallieren

Wie sich die App aktualisiert, was sie in deinen Automobilista-2-Ordner schreibt und wie du jede einzelne dieser Dateien zurückbekommst.

## Auf 0.8.3 aktualisieren

Sichere zuerst `%LocalAppData%\ZeroToApex\saves`. Diese Version funktioniert nur mit AMS2 V1.7.0; bleibst du auf dem Steam-Zweig `previousbuild`, behalt 0.8.2. Geh nach der Installation zu **Einstellungen** → **Spiel-Assets** → **Neu generieren** und öffne eine aktualisierte Karriere nicht wieder mit 0.8.2. [Versionen und Updates](DE-Versions-And-Updates) hat die Schritte.

## Die App aktualisieren

Die App sucht bei jedem Öffnen nach einer neuen Version. Gibt es eine, erscheint ein Feld mit der Überschrift **Update verfügbar**, der Versionsnummer, einer Liste **Was ist neu** und zwei Knöpfen.

**Was ist neu** ist eine Schlagzeile pro Änderung, mit der Anzahl der Änderungen daneben. **Details anzeigen** klappt den Absatz unter jeder Schlagzeile auf, **Nur Überschriften** faltet ihn wieder zusammen. Sind die Notizen einer Veröffentlichung nicht in dieser Form geschrieben, wird der Block einfach nicht gezeichnet, und der Rest des Feldes arbeitet wie gewohnt.

**Später** legt das Feld weg, bis du die App das nächste Mal öffnest. Über einem bereits gestarteten Rennen erscheint es nie.

Du kannst auch selbst danach suchen. **Einstellungen** → **Updates** zeigt **Current version** und einen Knopf **Nach Updates suchen** und antwortet mit **Du bist aktuell** oder mit der verfügbaren Version, gefolgt vom selben **Was ist neu**-Block und einem Knopf **Jetzt installieren**. Der Bildschirm mit dem Knopf **Spielen** schreibt die installierte Version unten links in die Ecke, mit derselben Statuszeile daneben.

**Jetzt installieren** lädt die Veröffentlichung herunter, zeigt dabei **Wird heruntergeladen…** mit einem Prozentwert, sagt dann **Neustart, um das Update anzuwenden…** und startet die App für dich neu. Geht etwas schief, lautet die Zeile **Update error** mit dem Grund, und es wird nichts installiert. Das Startfeld lässt dir danach nur noch **Später**; **Einstellungen** → **Updates** macht aus seinem Knopf wieder **Nach Updates suchen**, und dort probierst du es erneut. Die App nimmt Updates ausschließlich aus offiziellen Veröffentlichungen, und genau das sagt die Zeile unter dieser Überschrift.

Schließe Automobilista 2, bevor du eines installierst. Das Update schließt das Spiel nicht für dich und rührt deine KI-Dateien nicht an, aber die App startet sich zum Abschluss neu, und ein Spiel, das bereits läuft, behält die Version, mit der es gestartet ist. Die App formuliert es selbst so, wenn du dich an ein bereits geöffnetes Spiel hängen willst: *Windows only reads the overlay file when the game starts, so it has to be restarted.*

## Was ein Update mit deiner Karriere macht

Karrieren, Profile, Einstellungen und Logs liegen in `%LOCALAPPDATA%\ZeroToApex`, und das Installieren einer Version rührt diesen Ordner nicht an. Eine in einer neueren Version geöffnete Karriere wird aktualisiert, und zu einer älteren zurückzugehen wird nicht unterstützt. Ein Spielstand aus einem älteren Build öffnet sich nach dem Update mit seiner Schwierigkeit pro Kategorie, seinem Wettermodus, seiner Einstellung für gelbe Flaggen, seiner Telemetrie-Wahl und seinen Verträgen, wie sie waren. Kam deine Karriere aus einem Build, der seine Dateien unter dem alten Ordnernamen ablegte, findet die App sie trotzdem. Eine Karriere, die lose außerhalb des saves-Ordners liegt, wird beim nächsten Start dort einsortiert, Saison- und Meisterschaftswertungen eingeschlossen, und überschreibt dort nie eine neuere.

Was ein Update sehr wohl ändert, sind die eigenen Daten des Mods: Kalender, Serien und die Liste der empfohlenen Lackierungen. Die App prüft diese Daten bei jedem Start und kopiert die neue Fassung hinein, wenn sie sich geändert hat, sodass sie beim ersten Start nach der Installation ankommt – also bei dem Neustart, den das Update ohnehin für dich macht.

## Nach einem Update von Automobilista 2

Zwei Dinge lohnen sich, wenn das Spiel selbst aktualisiert wird.

Neue Autos und Strecken brauchen ihre Bilder. **Einstellungen** → **Spiel-Assets** → **Neu generieren**, was dir sagt, was es tun wird: *Nach einem AMS2-Update neu generieren, um neue Fahrzeuge und Strecken zu erfassen. Vorhandene Bilder bleiben erhalten; es werden nur fehlende erstellt.*

Hat der Mod das Spiel noch nicht eingeholt, bekommst du den Bildschirm **AMS2-Version nicht unterstützt**, der die Version nennt, die du hast, und die Versionen, die diese Mod-Version unterstützt, und der **Nach einem Mod-Update suchen** sowie **Trotzdem fortfahren (auf eigenes Risiko)** anbietet. Nimm das Erste vor dem Zweiten.

## Was der Mod in deinen Spielordner schreibt

Drei Dinge, und sie kommen auf drei verschiedenen Wegen zurück.

| Was | Wohin | Wer es zurücknimmt |
|---|---|---|
| KI-Aufstellungen für die Klassen, die du fährst | `UserData\CustomAIDrivers` | die App beim Schließen, **Originale wiederherstellen** und das Deinstallationsprogramm |
| `dinput8.dll`, die Datei, über die das Spiel den Mod lädt | neben der ausführbaren Datei des Spiels | die App beim Schließen und das Deinstallationsprogramm |
| Lackierungspakete, die du über **Skins** installiert hast | `Vehicles\Textures\CustomLiveries\Overrides` | niemand |

Bevor der Mod ein Startfeld schreibt, legt er deine eigene Datei für diese Klasse zur Seite und behält sie. Eine Datei, die er nie überschrieben hat, gehört ihm nicht und bleibt, wo sie ist.

`dinput8.dll` wird entfernt, wenn du die App schließt, Alt+F4 eingeschlossen, und beim nächsten Start aufgeräumt, falls die App abgeschossen statt geschlossen wurde. Windows löscht keine Datei, die das Spiel offen hält, also wartet die App bei laufendem Automobilista 2, bis sich das Spiel beendet, bevor sie sie entfernt; hält das Spiel länger durch als diese Wartezeit, erledigt es der nächste Start der App. Hattest du dort bereits eine eigene `dinput8.dll`, wird sie unter demselben Namen mit angehängtem `.ztobak` zur Seite gelegt und zurückgelegt, sobald die Kopie des Mods verschwindet.

## Deine ursprünglichen KI-Dateien zurückholen

Der Knopf sitzt auf dem Bildschirm mit **Spielen**, unten links in der Ecke, in derselben Zeile wie die Version: **Originale wiederherstellen**. Er wird zu **Ja, wiederherstellen** und **Abbrechen**, also zwei Klicks, weil er Dateien überschreibt. Wenn du mit dem Zeiger darauf gehst, siehst du die ganze Regel: *Der Karriere-Mod schreibt seine eigenen KI-Aufstellungen nach UserData\CustomAIDrivers und sichert dabei jede Datei, die du schon hattest. Das stellt deine Originale wieder her und entfernt die Dateien des Mods. Schließe zuerst AMS2; der Mod schreibt seine Aufstellungen beim nächsten Spielstart neu.*

Automobilista 2 muss geschlossen sein. Bei laufendem Spiel bekommst du **Schließe zuerst Automobilista 2 — seine Dateien werden benutzt, solange das Spiel läuft.** und es wird nichts angefasst. Kann die App nicht feststellen, ob das Spiel läuft, verweigert sie auf dieselbe Weise und zeigt stattdessen den aufgetretenen Fehler: Geschlossen ist der einzige Zustand, in dem sie handelt. Der Knopf ist außerdem ausgegraut, während die App das Spiel startet oder noch verbindet – lass diesen Bildschirm also erst zur Ruhe kommen.

Wenn es klappt, antwortet er **Fertig — {n} deiner Dateien wiederhergestellt, {n} Mod-Dateien entfernt.** Das sind zwei verschiedene Zahlen. Wiederhergestellt heißt: deine eigenen Dateien zurückgelegt. Entfernt heißt: die Startfelder des Mods in Klassen, in denen du nie eine eigene Datei hattest. Ist die erste Zahl kleiner, als du erwartet hast, ist das so gewollt: Er gibt nur zurück, was er genommen hat.

Die Wiederherstellung hält bis zum nächsten Start. Ein Druck auf **Spielen** schreibt die Startfelder des Mods vor dem Spielstart erneut, die namentlichen Rivalen kommen also zurück und deine Dateien gehen wieder zur Seite. Wenn du willst, dass dieser Ordner dauerhaft in Ruhe gelassen wird, deinstalliere, oder starte das Spiel nicht mehr aus der App.

Willst du lieber selbst nachsehen: Die Sicherungen liegen in genau diesem Ordner, direkt neben den Dateien, aus denen sie stammen. Deine ursprüngliche Datei behält ihren eigenen Namen, mit angehängtem `.careerbak`. Suchst du im Ordner nach diesem Wort, findest du jede Datei, die der Mod zur Seite gelegt hat. Eine davon von Hand zurückzulegen heißt: das Spiel schließen, die Fassung des Mods löschen und die Endung wegnehmen – der Knopf macht genau das, für alle auf einmal.

Der Knopf fasst genau diesen einen Ordner an und sonst nichts. `dinput8.dll` gehört nicht dazu und verschwindet, wenn du die App schließt.

Beide Zahlen landen im Protokoll, unter **Einstellungen** → **Support** → **Log ansehen**, sodass du hinterher nachsehen kannst, dass es gelaufen ist.

**Keine Konfiguration gefunden — schließe zuerst den Einrichtungsassistenten ab.** heißt, dass die App nicht weiß, wo Automobilista 2 installiert ist. Schließe den Willkommensassistenten ab, mit dem sich die App öffnet, wenn sie keine Konfiguration hat, und versuche es erneut.

## Deinstallieren

Deinstalliere **Zero to Apex** über Windows, so wie du alles andere deinstallierst.

Seine Bestätigungsseite trägt ein eigenes Kästchen, **Delete the application data**, und es ist zu Beginn nicht angehakt.

- Nicht angehakt bleibt `%LOCALAPPDATA%\ZeroToApex` mit deinen Karrieren, Profilen, Einstellungen und Protokollen liegen, wo es ist. Installiere die App später erneut, und sie nimmt sie direkt wieder auf.
- Angehakt wird dieser Ordner gelöscht, Karrieren eingeschlossen. Die App bewahrt nirgendwo sonst eine Kopie auf. Im Zweifel kopierst du den Ordner vorher woanders hin.

Danach räumt es den Spielordner auf, und dabei redet es mit dir:

1. Wenn Automobilista 2 offen ist: *Automobilista 2 is running and must be closed to restore your AI files and remove dinput8.dll from the game folder. Anything you have on track will be lost. Click OK to close it, or Cancel to stop the uninstall.* Ein Abbruch stoppt die Deinstallation, ohne dass etwas geändert wurde.
2. Wenn das Schließen nicht griff: *Could not confirm Automobilista 2 was closed. If it is still running, the next step may offer a retry.*
3. Es stellt die KI-Dateien genauso wieder her wie der Knopf und nimmt `dinput8.dll` wieder aus dem Spielordner heraus.
4. Wenn diese Datei noch gesperrt ist: *dinput8.dll may still be in use, or the restore step failed to run. Close Automobilista 2 and retry, or cancel and remove it by hand later.* Wiederhole, sobald das Spiel wirklich weg ist.
5. Wenn sonst etwas schiefging: *Cleanup finished with warnings (code N). If Automobilista 2 misbehaves, check for a leftover dinput8.dll in the game folder.* Die Deinstallation läuft trotzdem zu Ende. Die Zahl lohnt sich in einem Fehlerbericht.

Deine Daten werden zuletzt gelöscht, nach diesem Aufräumen. Brichst du bei einer der ersten beiden Abfragen ab, hört die Deinstallation dort auf, ohne dass etwas geändert wurde und ohne dass deine Karrieren angetastet werden. Brichst du bei der Abfrage zur gesperrten Datei ab, läuft die Deinstallation stattdessen bis zum Ende durch: Die Datei bleibt im Spielordner liegen, damit du sie von Hand löschst, und ein angehaktes **Delete the application data** nimmt trotzdem deine Daten mit.

## Was nach der Deinstallation zurückbleibt

Deine Lackierungen. Der Reiter **Skins** installiert Pakete in Automobilista 2 selbst, einen Ordner pro Auto unter `Vehicles\Textures\CustomLiveries\Overrides`, und das ist Spielinhalt und kein Mod-Inhalt: Das Spiel liest diese Lackierungen, ob dieser Mod installiert ist oder nicht, Pakete aus anderen Quellen liegen am selben Ort, und den Ordner leerzuräumen würde die Arbeit anderer Leute mitnehmen. Deshalb öffnet das Deinstallationsprogramm ihn nie. Um eine Lackierung loszuwerden, schließt du das Spiel, löschst den Fahrzeugordner, den du nicht mehr willst, und startest AMS2 wieder.

Deine Anzeigeeinstellung. Wenn du den Willkommensassistenten mit **Für mich beheben** das Spiel auf randlos hast stellen lassen, ging diese Änderung in die spieleigene Anzeigekonfiguration, und die Deinstallation macht sie nicht rückgängig. Eine Kopie der Datei im Zustand vor der Änderung liegt daneben. Stelle den Fenstermodus, den du willst, in den Videoeinstellungen des Spiels ein.

Deine eigenen KI-Dateien, worum es beim Wiederherstellungsschritt ja gerade geht. Nach einer Deinstallation enthält dieser Ordner das, was du hineingelegt hast, und nichts sonst.

## Ganz von vorn anfangen

Manchmal überlebt ein Fehler alles andere. Dann hilft nur noch eines: den Mod wieder in den Zustand von Tag eins versetzen. Die Reihenfolge zählt, und eine Falle steckt darin.

1. **Sichere zuerst deine Karrieren.** `%LOCALAPPDATA%\ZeroToApex\saves\profiles` ist der Ordner, in dem sie liegen. Kopiere ihn woanders hin – der Desktop reicht. Nichts, was in dieser Liste noch kommt, fragt vor dem Löschen nach.
2. **Deinstalliere über Windows**, nicht durch Löschen von Ordnern. Das Deinstallationsprogramm ist das, was deine eigenen KI-Dateien wiederherstellt und `dinput8.dll` wieder aus dem Spielordner nimmt; von Hand löschen überspringt beides. Beantworte seine Abfragen; der Abschnitt weiter oben geht jede einzelne davon durch.
3. **Lösche dann die beiden übrig gebliebenen Ordner.** Das ist die Falle: Es sind zwei, sie liegen am selben Ort, und ihre Namen unterscheiden sich nur durch die Leerzeichen.

   | Ordner | Was darin liegt |
   |---|---|
   | `%LOCALAPPDATA%\Zero to Apex` | Die Anwendung selbst, dort, wo das Installationsprogramm sie abgelegt hat |
   | `%LOCALAPPDATA%\ZeroToApex` | Deine Karrieren, Einstellungen, Protokolle und heruntergeladenen Daten |

   Lösche auch einen Ordner, den es noch von vor der Umbenennung gibt, falls du einen findest: `%LOCALAPPDATA%\AMS2Career`. Die Karrieren wurden automatisch aus ihm herausgeholt, er enthält also inzwischen nichts mehr, was du brauchst.
4. **Installiere erneut** und zeige dem Willkommensassistenten dein Spiel, so wie beim ersten Mal.
5. **Hol deine Karrieren zurück**, entweder über **Spielstand importieren** im Assistenten oder indem du den in Schritt 1 kopierten Ordner wieder dorthin legst, wo er war.

Zwei Dinge fasst eine saubere Neuinstallation nicht an, weil beide nicht zum Mod gehören: die Lackierungen, die du in Automobilista 2 installiert hast, und die randlose Anzeigeeinstellung, falls du sie den Assistenten hast ändern lassen. Beides steht weiter oben unter dem, was nach der Deinstallation zurückbleibt.

## Wenn etwas seltsam aussieht

- **„Ich habe deinstalliert und die Skins des Mods sind immer noch im Spiel“** – das sind Lackierungen, die du in Automobilista 2 installiert hast, keine Mod-Dateien, und das Deinstallationsprogramm lässt den Lackierungsordner des Spiels absichtlich in Ruhe. Schließe das Spiel und lösche unter `Vehicles\Textures\CustomLiveries\Overrides` die Fahrzeugordner, die du nicht mehr willst.
- **„Restore originals sagt, ich solle AMS2 schließen, und das Spiel ist geschlossen“** – ein zurückgebliebener Prozess zählt auch. Suche im Task-Manager nach AMS2AVX.exe und versuche es erneut. Ist die Meldung ein unbekannter Fehler statt dieser Zeile, ist die Prüfung selbst gescheitert und es wurde nichts angefasst, was so gewollt ist.
- **„Ich habe meine Dateien wiederhergestellt und die Fahrer des Mods stehen wieder im Feld“** – **Spielen** schreibt die Startfelder vor jedem Start neu. Die Wiederherstellung hält bis dahin.
- **„Die Wiederherstellung hat weniger Dateien zurückgelegt, als im Ordner liegen“** – sie gibt nur Dateien zurück, die sie zur Seite gelegt hat. Der Rest wurde nie überschrieben.
- **„Ich habe deinstalliert und das Spiel verhält sich weiter, als wäre der Mod da“** – eine `dinput8.dll`, die im Spielordner liegen geblieben ist, und genau darauf zielt die Aufräumwarnung. Lösche sie bei geschlossenem Spiel. Hattest du eine eigene, liegt ihre Kopie mit angehängtem `.ztobak` daneben; nimm die Endung weg, um sie zurückzulegen.
- **„Ich habe aktualisiert und ein Kalender oder eine Serie sieht immer noch aus wie vorher“** – die neuen Daten kommen beim ersten Start der App nach dem Update an. Schließe die App vollständig, öffne sie wieder und starte danach AMS2 neu, damit es die Startfelder erneut liest.
- **„Das Update-Feld kommt immer wieder“** – **Später** blendet es nur für diese Sitzung aus, nicht dauerhaft.
- **„Ich habe Delete the application data angehakt und will meine Karriere zurück“** – nirgendwo wurde eine Kopie aufbewahrt. Wenn du noch eine ältere `career.sav` hast, holt sie **Spielstand importieren** im Willkommensassistenten herein.

## Siehe auch

- [Installation](DE-Installing)
- [Wo dein Speicherstand liegt](DE-Where-Your-Save-Lives)
- [Voraussetzungen und Kompatibilität](DE-Requirements-And-Compatibility)
- [Lackierungen und Skin-Packs](DE-Skins-And-Liveries)
- [Gegner und Startfelder](DE-Rivals-And-Grids)
- [Versionen und Updates](DE-Versions-And-Updates)
- [Fehlersuche](DE-Troubleshooting)

---

[English](Updating-And-Uninstalling) · [Español](ES-Updating-And-Uninstalling) · [Português](PT-Updating-And-Uninstalling) · [Italiano](IT-Updating-And-Uninstalling) · **Deutsch** · [Français](FR-Updating-And-Uninstalling) · [Русский](RU-Updating-And-Uninstalling) · [한국어](KO-Updating-And-Uninstalling)

_Zero to Apex 0.8.3 - page reviewed 2026-12-22._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
