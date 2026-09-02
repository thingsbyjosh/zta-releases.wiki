# Die Uhr und der Kalender

Deine Karriere läuft auf einem echten, datierten Kalender, und das Datum bewegt sich nur, wenn du es bewegst.

## Wo das Datum steht

**Race** (der Reiter mit deinem Kalender) ist der Kalender. In seiner Kopfzeile steht **Real series · Calendar** mit der Zeile **Continuous clock · manage your schedule**, und die Pille rechts zeigt den heutigen Tag: Wochentag, Datum und Jahr. Klick auf die Pille, und die Liste springt zurück zum heutigen Tag; der Akzentbalken **TODAY** markiert dieselbe Stelle in der Liste. **Hub** (die Startseite) wiederholt das Datum neben **Next races**.

Die Daten sind echte Daten. Es gibt Schaltjahre, jeder Lauf fällt auf einen echten Wochentag, und beim Saisonwechsel behält ein Lauf seinen Platz im Monat statt seiner Nummer: Ein Rennen am dritten Sonntag im Juni ist auch nächstes Jahr am dritten Sonntag im Juni, obwohl das ein anderes Datum ist.

Die Liste ist nach Tagen gruppiert, älteste zuerst, mit Tag und Monat in der linken Spalte. Vergangene Tage stehen über **TODAY**, abgeblendet. Ganz unten, hinter einem Trenner **SEASON {{year}}**, bekommst du eine Vorschau auf die Auftaktläufe des nächsten Jahres, jeweils mit der Marke **NEXT SEASON**; sie sind abgeblendet und nicht anklickbar.

## Nichts bewegt die Uhr außer dir

Echte Zeit rührt dein Karrieredatum nicht an. Lass die App eine Woche offen, und es ist bei deiner Rückkehr immer noch derselbe Tag. Zwei Dinge bewegen es: Rennen fahren und springen.

Einen Lauf zu beenden setzt das Datum auf den Tag dieses Laufs. Liegt der Lauf, den du fährst, Wochen vor deinem bisherigen Stand, springt die Uhr diese Wochen mit dir, und alles weiter unten über ausgelassene Rennen gilt.

Alles andere läuft über denselben Dialog, **Jump forward in time**, erreichbar über:

| Bedienelement | Wo | Landet auf |
|---|---|---|
| **NEXT AVAILABLE** | Kopfzeile von **Race**, und auf **Hub**, solange du irgendwo gemeldet bist | Das nächste Rennen, das du tatsächlich bestreiten könntest – oder der erste Tag der Entscheidungswoche, wenn der früher kommt |
| **NEXT ENROLLED** | Kopfzeile von **Race** | Der nächste Lauf einer Serie, in der du bereits gemeldet bist |
| **GO TO DATE** | Kopfzeile von **Race**, hinter den Auswahlfeldern für Tag / Monat / Jahr | Das erste Rennen am oder nach dem gewählten Datum |
| **Jump to year {{year}}** | **Race**, sobald du nahe ans Ende der Liste scrollst | Der erste Lauf jener Saison |
| **GO TO NEXT EVENT** | eine Karte **SEASON RESULT** | Der nächste Lauf dieser Meisterschaft |
| **Go to next event of this championship** | **Season end** | Derselbe |

Die Uhr läuft nie rückwärts. Es gibt kein Bedienelement, das dich nach gestern bringt, die Jahresauswahl beginnt beim laufenden Jahr und reicht acht Jahre voraus, und die Monats- und Tageslisten schrumpfen so, dass du keinen bereits vergangenen Tag wählen kannst. Bekommst du trotzdem einen gesetzt, wird **GO TO DATE** ausgegraut und sagt dir: *Pick a date in the future, not one that already passed.*

Zwei Details zu **GO TO DATE**, die man leicht übersieht. Ein Datum zu wählen bewirkt für sich genommen nichts – nur die Schaltfläche öffnet den Dialog, du kannst es dir in den Auswahlfeldern also so oft anders überlegen, wie du willst. Und das gewählte Datum ist eine Untergrenze, kein Ziel: Ist an diesem Tag kein Rennen, landest du beim ersten bestreitbaren Rennen danach. Der Dialog nennt immer den Tag, auf dem du tatsächlich landest, lies also diese Zeile, statt etwas anzunehmen.

Du landest zum Beginn des Rennwochenendes, nicht am Renntag. Ein Lauf aus **Karting & Club** setzt dich auf den Renntag, ein Wochenende aus **Professional** oder **Works** zwei Tage davor. Das ist Absicht: Du kommst rechtzeitig zum Melden an, nicht am Morgen eines Rennens, das du schon verpasst hast. Ein Sprung bewegt die Uhr immer um mindestens einen Tag und nie über den Renntag hinaus, ein bereits begonnenes Wochenende lässt dich also mitten darin stehen.

## Der Sprungdialog, Zeile für Zeile

Er braucht mit Absicht zwei Klicks. Der erste Bildschirm sagt dir, was der Sprung kostet, und erst der zweite bewegt etwas.

Die erste Zeile lautet immer **You'll land on {{weekday}}, {{date}} {{year}}.** Darunter, sofern zutreffend:

- **That crosses into a new season.** Der Jahreswechsel und alles, was er entscheidet, passiert innerhalb dieses Sprungs. Siehe [Der Jahreswechsel](DE-Season-Rollover).
- **You will jump over the decision week of {{date}}, when the seats up for grabs are settled. It gets decided without you.** Die Woche löst sich trotzdem planmäßig auf; du liest das Ergebnis bei deiner Ankunft.
- **Races you'll miss**, ein roter Block, der jeden Lauf auflistet, den du auslassen würdest, nach Klasse gruppiert, jeweils mit Serie, Strecke und Datum.

Würdest du nichts auslassen, steht dort stattdessen **Between now and then you're not enrolled in anything. Nothing lost by jumping there.**

**Continue** führt zu **Jump to {{weekday}}, {{date}} {{year}}? This can't be undone.**, und **Confirm jump** ist der Klick, der die Uhr bewegt. **Back** kehrt zum ersten Bildschirm zurück.

Zwei Dinge kann er stattdessen sagen. **There's no race ahead to jump to right now.** heißt, dass sich nichts ergeben hat – bei **NEXT ENROLLED** meist, dass du überhaupt nirgends gemeldet bist, bei **NEXT AVAILABLE**, dass weder ein Rennen noch eine Entscheidungswoche vor dir liegt. **The jump didn't go through. Try again.** ist ein fehlgeschlagener Befehl, keine Regel; drück die Schaltfläche noch einmal.

## Was ein ausgelassenes Rennen kostet

Die Warnung sagt es unverblümt: *These races will count as a no-show. Each one means a DNF in the standings, a hit to your reputation and a contract penalty. Miss enough and you risk losing your seat before the season ends.*

Darunter passiert Folgendes: Der Lauf wird ohne dich gefahren. Die KI-Fahrer bestreiten ihn, die Meisterschaftstabelle bekommt ihre Punkte, und du wirst als Letzter ohne Punkte eingetragen, markiert **DNF**. Dieser Lauf ist weg; es gibt keinen Weg zurück zu ihm.

Der Rest hängt davon ab, ob hinter dem Cockpit ein Vertrag steht. Ein Lauf, für den du unter Vertrag stehst, drückt zusätzlich dein Rating und zählt gegen deine Saison beim Team, und sobald sich genug davon angesammelt haben, zerreißt sich der Vertrag von selbst – was zusätzlich Reputationspunkte und eine Ausstiegsgebühr kostet. Ein Lauf, den du auf eigene Rechnung gemeldet hast, kostet dich die Tabelle und sonst nichts.

Ein Wort in dieser Warnung gehört richtiggestellt, denn es ist dieselbe Verwechslung, die die App oben rechts in der Ecke begeht. Was ein Fernbleiben Rennen für Rennen bewegt, ist dein **Rating**, die vierstellige Zahl. Die Ecke der App zeigt diese vierstellige Zahl unter dem Kürzel **REP**, und dieses Kürzel ist falsch: Es ist dein Rating, nicht dein Reputationspunktestand. Es wird korrigiert. Deine Reputationspunkte sind die kleine Zahl in **Market** (dem Fahrermarkt) unter **REPUTATION**, und das Einzige hier, was sie berührt, ist ein Vertragsbruch. [Glossar](DE-Glossary) trennt beides vollständig auf.

## Ein Rennen pro Tag, und was „Tag“ bedeutet

Hält ein Tag mehr als eine Karte, steht in der Tagesspalte **One race per day**. Das ist wörtlich gemeint, und es hat Zähne: Fährst du das eine, wird das andere ein **DNF**.

Ein Lauf belegt aber nicht nur seinen Renntag. Er belegt sein Wochenende, und wie viel davon, hängt daran, wie hoch die Serie auf der Leiter sitzt – nicht daran, was für Autos fahren. **Paddock** (das Fahrerlager) schreibt **TIER {{n}}** auf jede Serie, und **Tree** benennt dieselben sieben Stufen; dort prüfst du also, in welche Zeile eine Meisterschaft fällt.

| Wo die Serie sitzt | Belegte Tage |
|---|---|
| **Karting & Club** | nur der Renntag |
| **Grassroots** bis **International** | der Vortag und der Renntag |
| **Professional** und **Works** | der Renntag und die zwei Tage davor |
| Jeder Lauf über 24 Stunden | der größte Teil der Woche darum herum, unabhängig von der Stufe |

Zwei Rennen an verschiedenen Tagen können sich also trotzdem in die Quere kommen, und das ist der übliche Grund, warum ein Konflikt auftaucht, wo du keinen erwartet hast. Die eine Ausnahme in die andere Richtung: Zwei Läufe auf derselben Strecke am selben Tag bleiben beide offen, wenn ihre Startzeiten weit genug auseinanderliegen, dass du beide fahren kannst. Verschiedene Strecken am selben Tag gehen nie, egal wie weit die Startzeiten auseinanderliegen – du kannst nicht an zwei Orten sein.

Du siehst das alles auf drei Wegen. Läufe, die kollidieren, tragen den bernsteinfarbenen Chip **Clash**, die Kopfzeile zählt sie unter **YOUR COMMITMENTS** als **{{enrolled}} enrolled · {{clashes}} clashes**, und ein Klick auf einen kollidierenden Lauf stoppt dich mit **Schedule conflict**: *You already have {{series}} that day. Racing this will mark that race as a DNF. Continue?* Deine Wahl ist **Race anyway** oder **Cancel**. Bis du wählst, ist nichts verloren.

Nachdem du gefahren bist, gehen die übrigen Läufe des Tages auf anderen Strecken für den Rest des Tages auf **Elsewhere**. Sie kommen nicht zurück: Bewege die Uhr weiter, und sie liegen schlicht hinter dir. Ein zweiter Lauf auf **derselben** Strecke bleibt startbar, wenn seine Startzeit nach dem gefahrenen Rennen noch Platz lässt.

Historische Läufe stehen außerhalb von all dem. Sie tragen **Free time · no clock**: Sie bewegen das Datum nicht, kollidieren nie mit etwas und nichts kollidiert mit ihnen. Ein historischer Lauf kann also am selben Wochenende wie ein echter liegen und kostet dich nichts. Siehe [Memories](DE-Memories).

## Verträge und dein Kalender

Eine Unterschrift meldet dich für die ganze Saison dieser Serie an, mit vom Team übernommenem Startgeld. Jeder ihrer Läufe erscheint in deinem Kalender mit der Marke **Enrolled**, und bei jedem einzelnen wirst du nun erwartet.

Für welche Saison, ist allerdings der Teil, der viele kalt erwischt. **Paddock** sagt es in seiner Kopfzeile: **Signing for {{year}}**. Unterschreibst du im Transferfenster, ist das Jahr das kommende, am Tag der Unterschrift landet also nichts in deinem Kalender – die Läufe treffen ein, wenn die Uhr den 31. Dezember überquert. Nur ein Deal für die laufende Saison meldet dich sofort an.

Ein Angebot, dessen Saison sich mit einer überschneidet, in der du bereits gemeldet bist, trägt den Chip ⚠ **Calendar conflict**, und beim Darüberfahren werden sie aufgelistet: **Clashes with: {{list}}**. Er liest die ganze Saison statt nur den nächsten Lauf, eine Kollision im August ist im Februar also bereits markiert. Er wird in **Market** gezeichnet, nicht auf einem Cockpitblatt in **Paddock**, und ausgeblendet ist er nur bei Angeboten, die du bereits abgelehnt hast – ein umworbenes oder rating-gesperrtes Angebot zeigt ihn weiterhin, nur abgeblendet wie der Rest der Karte.

Der Chip hat einen blinden Fleck, und ausgerechnet der ist wichtig. Er wiegt das Angebot gegen die Läufe, die dir **in diesem Jahr** noch bleiben. Unterschreibst du im September, ist der größte Teil der Saison schon vorbei; unterschreibst du in der Entscheidungswoche, ist fast nichts mehr da, womit es kollidieren könnte, und der Deal gilt ohnehin fürs nächste Jahr. Ein im Fenster unterschriebenes Angebot kann also sauber zurückkommen und dir trotzdem im März einen Kalender voller Kollisionen bescheren. Bevor du im Fenster unterschreibst, öffne jede Serie in **Championships** und vergleiche die Termine unter **THE SEASON**.

Nichts begrenzt, wie viele Verträge du hältst, solange keiner davon exklusiv ist. Vier Verträge sind vier volle Kalender übereinandergelegt, und kein Dialog hält dich davon ab, sie einen nach dem anderen zusammenzustellen – jede Unterschrift prüft nur die Saisons, die du vorher schon hattest. Sieht der Terminplan nach dem vierten unmöglich aus, ist das der Terminplan, den du gebaut hast; hinaus führen nur eine Saison voller DNFs oder das Zerreißen von etwas.

Und etwas zu zerreißen räumt den Kalender nicht. Einen Vertrag zu brechen nimmt dir das Cockpit, das Gehalt und das Team und kostet dich Ausstiegsgebühr und Reputation – die Meldung aber bleibt. Diese Läufe erscheinen den Rest der Saison weiter als **Enrolled**, und sie auszulassen schreibt weiterhin ein **DNF** in die Tabelle dieser Meisterschaft. Was sie nicht mehr tun, ist deinem Rating zu schaden oder dich ein Cockpit zu kosten, das du gar nicht mehr hast.

Der Jahreswechsel räumt es auf. Beim Wechsel kommen nur Serien unter Vertrag mit noch laufender Saison wieder als gemeldet zurück, Startgeld übernommen. Alles, was du auf eigene Rechnung gefahren bist, beginnt das neue Jahr außerhalb deines Kalenders, und du meldest dich wieder an, indem du ein Rennen meldest.

## Vorsaison und die Termine des Marktes

Die Tagesleiste trägt auch die Termine des Marktes, denn das sind Tage, an denen du anwesend sein solltest, obwohl an ihnen kein Rennen stattfindet.

Der 1. September bekommt eine einzelne Zeile mit der Marke **Paddock open**: Ab diesem Tag ist das Transferfenster offen. Das Fenster selbst wird nicht Tag für Tag gezeichnet – dreieinhalb Monate leerer Zeilen würden den Kalender begraben –, diese eine Zeile ist also alles, was du dafür bekommst.

Die Entscheidungswoche wird Tag für Tag gezeichnet, denn das sind die Tage, die über deine nächste Saison entscheiden. Sie beginnt am 15. Dezember, und jeder Tag von dort bis zum Jahresende trägt **Teams are deciding**. Sie als Woche zu lesen ist das, was viele kalt erwischt: Sie hört nach sieben Tagen nicht auf, sondern läuft bis zum 31. Dezember.

Deine erste Saison fährt davor ihren eigenen, komprimierten Zyklus. Das Fenster ist vom ersten Tag an offen, der 1. Januar trägt also **Paddock open**, und eine siebentägige Entscheidungswoche läuft ab dem 15. Februar. Die schließt tatsächlich nach sieben Tagen, und die üblichen Markierungen am 1. September und 15. Dezember stehen später im selben Jahr trotzdem da.

**NEXT AVAILABLE** behandelt den ersten Tag einer Entscheidungswoche als eigenständiges Ziel: Fällt er vor das nächste Rennen, das du bestreiten kannst, hält der Sprung dort an. Ohne Cockpit ist das der eine Termin im Jahr, an dem es sich lohnt, anwesend zu sein, und genau das hindert den Sprung daran, darüber hinweg in den Januar zu fliegen.

Angebote altern, während die Uhr läuft, und ein Sprung lässt sie alle auf einmal altern. Eine Angebotskarte sagt **Expires in {{n}} wk**, und ihre Post sagt **{{n}} weeks to reply**; danach wird sie zu **Offer expired**, mit ausgeschriebenem Grund – *The time to reply ran out, so this seat is no longer yours to take* oder *This offer belongs to a transfer window that has already closed*. Vier Monate vorzuspringen, um ein Rennen zu erreichen, heißt auch, über jedes offene Angebot auf deinem Schreibtisch hinwegzuspringen. Siehe [Der Fahrermarkt](DE-The-Driver-Market) und [Paddock](DE-Paddock).

Den 31. Dezember zu überqueren führt immer den Jahreswechsel aus, auf der Stelle, einmal je überquertem Jahr. Es gibt keine Möglichkeit, darüber hinauszugehen und ihn später abzurechnen. Siehe [Der Jahreswechsel](DE-Season-Rollover).

## Sonderevents laufen auf einer anderen Uhr

Die Karriereuhr gehört dir. **Special events** laufen auf echter Zeit von unseren Servern, weshalb ihre Karten in echten Tagen zählen – **STARTS IN {{count}} DAYS**, **LIVE · {{count}} DAYS**, **FINISHED** – und weshalb es kein einziges davon öffnet oder schließt, wenn du deine Karriere um sechs Monate vorstellst. Weil das Zeitfenster vom Server kommt und nicht von deinem Rechner, öffnet eine falsch gestellte PC-Uhr auch kein Event zu früh und schließt keines zu spät, und der Countdown läuft korrekt weiter, während du offline spielst. Siehe [Special Events](DE-Special-Events).

## Wenn etwas nicht stimmt

- **„Ich habe meinen Vertrag gekündigt, und die Rennen stehen immer noch in meinem Kalender“** – so funktioniert es. Einen Vertrag zu brechen nimmt das Cockpit, nicht die Meldung; diese Läufe bleiben bis zum Jahreswechsel **Enrolled**. Sie auszulassen schreibt weiterhin ein **DNF** in die Tabelle, rührt aber dein Rating nicht mehr an.
- **„Der Markt hat mich nie gewarnt, dass mein Kalender kollidiert“** – der Chip ⚠ **Calendar conflict** wiegt das Angebot gegen die Rennen, die dir in diesem Jahr noch bleiben, und ein im Transferfenster unterschriebener Deal gilt fürs nächste Jahr. Im September und Dezember ist kaum noch etwas da, womit er kollidieren könnte, der Chip bleibt also still, und die Kollisionen tauchen im März auf. Vergleiche vor der Unterschrift die Termine unter **THE SEASON** in **Championships**.
- **„Ich habe ein DNF für ein Rennen bekommen, für das ich nie gemeldet habe“** – doch, du warst gemeldet. Ein Vertrag meldet dich für die ganze Saison dieser Serie an, und die Meldung überlebt den Vertrag.
- **„Ich habe unterschrieben, und in meinem Kalender ist nichts erschienen“** – prüfe **Signing for {{year}}** in der Kopfzeile von **Paddock**. Ein Deal aus dem Fenster gilt für die nächste Saison; seine Läufe treffen ein, wenn die Uhr den 31. Dezember überquert.
- **„Zwei Rennen am selben Tag, und eines wurde ein DNF“** – ein Rennen pro Tag, und ein Lauf belegt sein ganzes Wochenende, nicht nur sein Datum. Der Dialog **Schedule conflict** hat das Rennen benannt, das du aufgibst, bevor du bestätigt hast.
- **„Diese beiden liegen Tage auseinander, und die App nennt es trotzdem eine Kollision“** – je höher eine Serie auf der Leiter sitzt, desto mehr vom Wochenende belegt sie. Ein Lauf aus **Professional** oder **Works** hält den Renntag und die zwei Tage davor, ein Lauf über 24 Stunden den größten Teil der Woche.
- **„Ich habe vier Verträge unterschrieben, und jetzt ist jedes Wochenende ein Konflikt“** – nichts begrenzt die Zahl der Verträge, solange keiner exklusiv ist, und jede Unterschrift prüft nur die Saisons, die du vorher hattest. Vergleiche die Kalender selbst, bevor du den nächsten unterschreibst.
- **„Die Entscheidungswoche läuft immer noch, und es ist fast Januar“** – die im Dezember läuft vom 15. Dezember bis zum Jahresende, nicht sieben Tage. Nur die Februarwoche deiner ersten Saison schließt nach sieben.
- **„Ich bin zum nächsten Rennen gesprungen und kam ohne Cockpit zurück“** – die Liste **Races you'll miss** auf dem ersten Bildschirm des Sprungs ist das, was dieser Sprung kostet. Genug ausgelassene Läufe unter Vertrag beenden den Vertrag von selbst.
- **„Ich habe ein Datum gewählt, und nichts ist passiert“** – die Auswahlfelder springen nicht. **GO TO DATE** tut das, und es bleibt ausgegraut, bis das Datum vollständig und in der Zukunft ist.
- **„GO TO DATE hat mich woanders hingebracht“** – das Datum ist eine Untergrenze. Ist an dem Tag kein Rennen, landest du beim ersten danach, und der Dialog nennt diesen Tag vor der Bestätigung.
- **„NEXT ENROLLED sagt, es liege kein Rennen mehr vor mir“** – du hast keine Meldung mit einem noch ausstehenden Lauf. Nutze **NEXT AVAILABLE**, das alles betrachtet, was du bestreiten könntest.
- **„Meine Meisterschaft ist am 1. Januar verschwunden“** – nur Serien unter Vertrag mit noch laufender Saison werden übernommen. Eine Serie, die du auf eigene Rechnung bestritten hast, beginnt das Jahr außerhalb deines Kalenders; melde dich für eines ihrer Rennen, und du bist wieder drin.
- **„Das Event sagt drei Tage, meine Karriere ist aber im August“** – Sonderevents laufen auf echter Zeit, nicht auf Karrierezeit. Dein Karrieredatum hat keinen Einfluss auf ihre Zeitfenster.

## Siehe auch

- [Race](DE-Race)
- [Der Hub](DE-Hub)
- [Verträge](DE-Contracts)
- [Der Fahrermarkt](DE-The-Driver-Market)
- [Paddock](DE-Paddock)
- [Der Jahreswechsel](DE-Season-Rollover)
- [Championships](DE-Championships)
- [Memories](DE-Memories)
- [Special Events](DE-Special-Events)
- [Glossar](DE-Glossary)

---

[English](The-Clock-And-The-Calendar) · [Español](ES-The-Clock-And-The-Calendar) · [Português](PT-The-Clock-And-The-Calendar) · [Italiano](IT-The-Clock-And-The-Calendar) · **Deutsch** · [Français](FR-The-Clock-And-The-Calendar) · [Русский](RU-The-Clock-And-The-Calendar) · [한국어](KO-The-Clock-And-The-Calendar)

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
