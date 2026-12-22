# Geld

Credits sind die einzige Währung der Karriere. Du verdienst sie auf der Strecke, und du gibst sie aus, um an die nächste Startlinie zu kommen. Jeder Bildschirm, der dir etwas abbucht, nennt den Betrag, bevor du irgendetwas drückst.

Eine neue Karriere beginnt mit 20.000. Eine im Modus **Sandbox** angelegte Karriere beginnt stattdessen mit 10.000.000.

## Wo du deinen Kontostand abliest

Die obere Leiste trägt ihn auf jedem Bildschirm als Pille: **₡ 20,000**. Sie frischt sich von allein auf, ein paar Sekunden nach jeder Abbuchung, und sofort nach jedem Knopf, den du drückst. Ein gerade gekauftes Auto oder eine gerade unterschriebene Karte taucht dort also auf, ohne dass du den Bildschirm verlassen musst.

Rechts von der Pille, hinter den Fensterknöpfen, sitzt dein Name mit der Beschriftung **RATING** und einer Zahl darunter. **Diese Zahl ist kein Geld und auch nicht deine Reputationspunkte: Sie ist dein Rating.** Deine Reputationspunkte sind die kleinere Zahl auf der **REP**-Karte der **Ergebnisse**. [Glossar](DE-Glossary) nimmt die beiden richtig auseinander.

| Wo | Was dort steht |
|---|---|
| Pille in der oberen Leiste | Dein Kontostand, auf jedem Bildschirm |
| **Garage** | Derselbe Stand, über deinen Autos und deinem Vertrag |
| **Ergebnisse** → **Guthaben** | Vor diesem Rennen → danach, mit der Veränderung |
| **Dieses Auto kaufen?** | Der Preis, und **Guthaben** vorher → nachher |
| **Garage** → **Verkaufspreis** | Was ein eigenes Auto zurückbringen würde |
| **Vor dem Rennen** → **PER-RACE COSTS** → **DU ZAHLST** | Was von deinem Konto abgeht, um dieses Rennen zu starten |
| **Rennen**, auf einer Laufkarte → **PREISGELD** | Was ein Sieg in diesem Lauf zahlt |

Zwei Schreibweisen desselben Geldes sind im Umlauf. Die obere Leiste, die **Ergebnisse** und die **Garage** schreiben **₡ 12,500**; der Vorrennen-Bildschirm, der Kalender, das Paddock und der Kaufdialog schreiben **Cr 12.500**. Dieselben Credits, andere Formatierung.

Jede Geldbewegung wird mitgeschrieben. **Einstellungen** → **Support** → **Aktivitätsprotokoll** → **Log ansehen** öffnet die Datei. Darin steht eine Zeile pro Abbuchung und pro Zahlung, der Reihe nach, mit dem Kontostand danach. Wenn du dir eine Zahl nicht erklären kannst, diese Datei kann es.

## Was ein Rennen zahlt

**Ergebnisse**, der Ergebnisbildschirm, hat ein Feld **Money**. Es listet jeden Posten der Abrechnung auf und schließt mit **Net**. Die Zeilen ergeben zusammen immer den Nettobetrag: Dazwischen ist nichts versteckt.

| Zeile | Was sie ist |
|---|---|
| **Prize** | Die Prämie für deine Zielposition |
| **Sauberes Rennen** | Ein Viertel obendrauf, wenn das Rennen sauber war |
| **Ergebnisprämie** | Ein Bonus, den dein Team für Top zehn, Top fünf oder einen Sieg zahlt |
| **Saison-Anmeldegebühr der Serie** | Getrennt gezeigt und als **bereits bezahlt** markiert: nicht Teil des Netto |
| **Strafe für Team- oder Autowechsel mitten in der Saison** | Getrennt gezeigt und als **bereits bezahlt** markiert: nicht Teil des Netto |
| **Gehalt** | Dein Lohn pro Rennen, auf einem Cockpit, das einen zahlt |
| **Sponsorenauszahlung** | Ein erfülltes Sponsorenziel |
| **Kostenübernahme** | Der Anteil an den Fahrzeugkosten dieses Rennens, den das Team übernommen hat |
| **Startgebühr**, **Costs**, **Deductible**, **Reisekosten** | Was das Rennen dich gekostet hat |

Sponsorenkarten setzen eigene Zeilen dazu, wenn sie auslösen: bei einer Einkommenskarte ein Markenname mit seinem Auslöser, bei einer Karte, die eine Rechnung senkt, **Tyre discount**, **Fuel discount**, **Entry discount**, **Rental discount** oder **Travel discount**.

Das **Prize** richtet sich nach der Zielposition, von der Siegprämie abwärts. Jeder Platz zahlt weniger als der davor, bis es auf den Boden darunter trifft. Dieser Boden ist das, was ein gewerteter letzter Platz immer noch zahlt, und er ist umso größer, je höher die Stufe der Kategorie liegt. **Rennen**, dein Kalender, zeigt die Siegprämie auf jeder Laufkarte als Chip **PREISGELD** – das ist die Zahl, die du gegen die Meldekosten hältst.

Die **Ergebnisprämie** ist Geld, das das Team stellt, ohne Vertrag gibt es also keine. In Profiserien nimmt dein Vertrag keinen Anteil mehr vom Preisgeld: Du bekommst dein Gehalt plus eine Prämie für Top Ten, Top Five und Sieg. Junior- und Einstiegsserien haben keine Prämie. Gehälter und Cockpitpreise wachsen mit dem Preisgeld der Serie.

Neben dem Rennen selbst kommt Geld aus drei Richtungen: aus einem Handgeld, wenn du ein Angebot unterschreibst, das eines trägt; aus dem Saisonabschlussbonus, der beim Ende einer Meisterschaft auftaucht (**SEASON COMPLETE**, mit Credits, XP und REP für deine Endposition); und aus einem einmaligen Ersatzeinsatz, den du in **Posteingang**, deinem Postfach, annimmst. Dessen Honorar steht in der Einladung und wird nach dem Rennen ausgezahlt.

Das **Karrieretempo**, beim Erstellen der Karriere gewählt, skaliert das alles: *Du verdienst 25% mehr Geld, REP und XP* auf Leicht, 25% weniger auf Schwer. Es skaliert, was du verdienst, und nie, was du bezahlst, und lässt sich später in den **Einstellungen** ändern, ab deinem nächsten Ergebnis. Auf **Normal** deckt das Siegerpreisgeld, was der Lauf einen Privatfahrer in einem Mietwagen kostet; ein fünfter Platz kann trotzdem Geld verlieren, und auf Schwer, wo die Preisgelder niedriger sind, kann auch ein Sieg dich noch kosten.

## Was der Start ins Rennen kostet

Der Vorrennen-Bildschirm hat das Feld **PER-RACE COSTS**, und das ist die vollständige Rechnung für dieses Rennen, bevor du irgendetwas drückst.

Mit einem eigenen Auto teilt sie sich in **Tyres**, **Fuel**, **Betriebsstoffe** und **Versicherung**. Beim Mieten fällt das alles zu einer Zeile zusammen, **Car rental (all-in)**. Unter beiden Fassungen folgen **Race entry**, **Season entry** und **Reisekosten**, dann **Covered (team/spon.)** als Abzug, wenn dein Vertrag einen Teil übernimmt, und ganz unten **DU ZAHLST**. Rabatte aus Sponsorenkarten stehen nicht in diesem Feld: Sie landen später in **Ergebnisse**.

**DU ZAHLST** ist das, was dieses Rennen dich kostet, und die Zeile **geschätzte Gesamtkosten des Rennens** unter den Knöpfen wiederholt genau diese Zahl. In keiner der beiden steckt der Kauf eines Autos. Ein Kauf ist auf dem Knopf **Buy** selbst ausgepreist, und **Dieses Auto kaufen?** zeigt dir, was danach übrig bleibt.

Einige Rennen verlangen gar nichts und sagen das in dieser Tafel statt einer Liste: Das Kalibrierungsrennen und Ersatzläufe zeigen freie Teilnahme, ein Tryout zeigt **Kostenloses Tryout** mit *No cost — the team provides the car* und kostet nichts, und ein Werkscockpit ersetzt die ganze Aufschlüsselung durch **Factory salary / race** und *seat costs covered by the team*.

Ein paar Einzelheiten, bevor sie dich überraschen:

- **Season entry** erscheint bei deinem ersten Rennen einer Serie in einem Jahr und in diesem Jahr nicht noch einmal, der Saisonauftakt kostet also mehr als der Rest. Ein Vertragscockpit bezahlt sie nicht.
- **Tyres**, **Fuel** und **Betriebsstoffe** skalieren mit der Renndistanz. Ein Lauf über vierzig Runden kostet im selben Auto mehr als einer über achtzehn.
- **Tyres** und **Fuel** werden anschließend danach berechnet, was das Rennen dem Auto tatsächlich abverlangt hat. Pflegst du sie, sinkt die Rechnung; misshandelst du sie, steigt sie. **Betriebsstoffe** und **Versicherung** bewegen sich nicht. Für eine Miete gilt nichts davon: Die ist all-inclusive zum Festpreis.
- **Reisekosten** ist die Etappe von der zuletzt gefahrenen Strecke zu dieser. Innerhalb eines Landes ist sie klein, ein anderes Land auf demselben Kontinent kostet mehr, und über Kontinente hinweg kostet es am meisten. Die erste Etappe einer Karriere startet bei der Nationalität auf deiner Fahrerkarte. Fiktive Strecken werden als der reale Ort abgerechnet, für den sie stehen: Ein Rennen auf dem Azure Circuit ist eine Reise nach Monaco – siehe [Erfundene Strecken](DE-Fictional-Tracks).
- **Kostenübernahme** kann nie größer sein als die Melde- und Fahrzeugkosten, die dir wirklich berechnet wurden. Es erstattet eine Rechnung und wird nie zu Geld obendrauf.
- Der Kostenrabatt einer Sponsorenkarte senkt nur eine Zeile, die dir wirklich berechnet wurde. Einem Werkscockpit werden gar keine Fahrzeugkosten berechnet, ein Reifen- oder Spritrabatt findet dort also nichts. Eine Miete wiederum wird als die eine Zeile **Car rental (all-in)** abgerechnet, an die nur ein **Rental discount** herankommt.

Mitten in der Saison Auto, Lackierung oder Team zu wechseln kostet zusätzlich Geld und Reputation: Der Vorrennen-Bildschirm nennt die Zahl und warnt *Switching colours mid-season costs −Cr N, settled after the race, and your image with sponsors takes the hit.* Die Strafe erscheint dann in den **Ergebnissen** als eigene Zeile. Zwischen Saisons ist der Wechsel kostenlos, und das erste Rennen einer neuen Saison wird nie berechnet. Einen Vertrag zu zerreißen kostet eine Entschädigung und Reputation; das **Paddock** zeigt den Preis, bevor du etwas anfasst. [Verträge](DE-Contracts) behandelt beides.

## Schäden, Selbstbeteiligung und Prämie

Schäden erreichen dein Konto zweimal, an zwei verschiedenen Stellen, und die beiden sind leicht zu verwechseln.

Die Zeile **Deductible** in **Ergebnisse** ist die pro Rennen. Sie ist deine Selbstbeteiligung an der Reparaturrechnung dieses Wochenendes, und sie skaliert damit, wie schwer das Auto wirklich getroffen wurde: Nach einem sauberen Rennen ist sie null oder nahe daran, und je härter es das Auto erwischt hat, desto größer wird sie. Was das Auto abbekommt, wird aus dem Spiel selbst gemessen, Bauteil für Bauteil, und das am schwersten getroffene Bauteil bestimmt den Betrag.

Nach einem Rennen sagt die Geldaufschlüsselung der **Ergebnisse**, wer welche Kosten trägt: du, dein Team oder der Sponsor. Die Bedingungen eines Angebots sagen, was das Team deckt, und bei Verträgen, die dein Cockpit Lauf für Lauf bezahlen lassen, deckt das Team Schäden, Reifen, Auto und Startgeld. Andere Verträge können dir einen Teil der Reparaturrechnung lassen.

Ein Neustart des Rennens wischt die Tafel sauber. Schäden aus einem abgebrochenen Versuch wandern nicht in die Abrechnung des beendeten Versuchs. Ein Unfall, ein Neustart und ein sauberer zweiter Lauf kosten dich also nichts an Reparatur.

Die **Insurance premium** ist die jährliche. Sie lebt auf dem Bildschirm **Season end** als roter Block: *Mandatory season premium, billed per contract. A cleaner season lowers next year's premium.* Sie wird einmal im Jahr für jeden Vertrag berechnet, den du beim Jahreswechsel hältst, und bepreist danach, wie schnell die Autos dieser Serie sind, wie viel Schadensrisiko deine Vertragsart trägt und wie sauber deine Saison war. Weil sie sich nach gehaltenen Verträgen richtet und nicht nach gefahrenen Rennen, wird ein Cockpit, das du im Transferfenster für die kommende Saison unterschrieben hast, schon bei diesem Jahreswechsel berechnet – bevor es einen einzigen Lauf gefahren hat. Kannst du sie nicht decken, wird sie ausgelassen, statt dich ins Minus zu drücken, und später abgebucht, sobald du kannst.

Das Team schreibt dir außerdem über Reparaturen, und der Betreff sagt dir, wie du dastehst. Mit einer guten Sauberkeitsbilanz im Rücken heißt die Post **Repair bill: {track}**, und das Team winkt ab. Rutscht diese Bilanz, kommt dieselbe Post als **That's twice now: {track}** und dann als **This is now a pattern: {track}**, das offen sagt, dass Teams solche Zahlen lesen, wenn sie entscheiden, wen sie behalten. Es ist eine Notiz, keine zweite Abbuchung: Das Geld ist längst in **Ergebnisse** abgegangen.

## Kaufen, mieten, verkaufen

Ein Auto zu kaufen kostet seinen Preis einmal, und das Auto ist deins, in der Lackierung, in der du es gekauft hast, bis du es verkaufst. Mieten nimmt jedes Mal, wenn du fährst, einen Anteil des Fahrzeugwerts und deckt Verbrauchsmaterial und Versicherung in dieser einen Zahl.

Ein eigenes Auto zu betreiben ist pro Rennen meist günstiger, als dasselbe zu mieten, und in den schnellen Klassen deutlich günstiger. Eine Regel ist es aber nicht. Eine Miete ist ein fester Anteil am Fahrzeugwert, ganz gleich, was du damit anstellst, während deine eigenen Betriebskosten mit der Distanz wachsen und damit, wie hart du das Auto rannimmst. In den billigsten Kategorien kann ein langes, schlecht gefahrenes Rennen im eigenen Auto also über der Miete herauskommen. Der Vergleich, den du ziehst, sind die vier Zeilen für ein eigenes Auto im Vorrennen-Feld gegen die eine Zeile **Car rental (all-in)**. Und wie lange ein Auto braucht, um sich zu amortisieren, schwankt je nach Kategorie enorm: In den teuren Prototypen- und Epochenklassen ist eine Miete ein so großer Anteil am Fahrzeugwert, dass sich Kaufen innerhalb einer Saison lohnt, während in den günstigen Einstiegskategorien Mieten sehr lange die vernünftige Option bleibt. Das Feld liefert dir beide Zahlen: Rechne für das Auto vor dir nach, statt etwas anzunehmen.

Ein Kauf läuft immer über eine Bestätigung. **Dieses Auto kaufen?** nennt Auto, Preis und deinen **Guthaben** vorher → nachher, und Escape oder ein Klick daneben bricht ab. Diesen Dialog gibt es, weil die Knöpfe zum Kaufen und zum Mieten direkt nebeneinanderliegen.

**Du kannst ein eigenes Auto verkaufen**, in der **Garage**. Es bringt 40% von dem zurück, was du dafür bezahlt hast (nicht vom Listenpreis, wenn du es mit Event-Rabatt gekauft hast), abzüglich dessen, was die damit gefahrene Distanz kostet, bis auf 20% bei 10.000 km. Autos, die vor 0.8.3 gekauft wurden, verkaufen sich auf die alte Art, nach dem Neupreis. Nicht verkaufen kannst du ein Auto, das für ein noch nicht abgerechnetes Rennen gemeldet ist, das einzige Auto für einen aktiven Vertrag oder ein geschenktes.

Auch Sponsorenkarten lassen sich verkaufen: **Sponsoren** zeigt auf jeder Karte **Verkaufen für**, und der Hinweis auf dem Bildschirm nennt den Satz: *sell at 40% of price paid*. Siehe [Sponsorenkarten](DE-Sponsor-Cards).

Epochenautos sind die Ausnahme von der ganzen Ökonomie. Beim ersten Öffnen von **Erinnerungen** bekommst du eines geschenkt – *Your first period car: a 1967 F1. It is yours, no charge* –, und jede weitere Epoche öffnet sich, indem du ihr Auto einmal kaufst. Der Preis steht an der Leiste, und wechselnde Events bieten diese Autos rabattiert an.

## Warum die eine Serie zahlt und die andere nicht

Prämien, Startgelder, Kaufpreise und Mietsätze sind pro Kategorie festgelegt, nicht pro Rennen, und die Kategorien unterscheiden sich mit Absicht im Charakter. Eine Taschengeldserie hat kleine Kosten und kleine Prämien. Eine gesponserte oder eine Werkskategorie verlangt und zahlt ein Vielfaches. Und die Epochenkategorien laufen auf einer bewusst dünnen Prämienstruktur.

Letzteres ist die übliche Ursache dafür, dass sich eine Serie falsch anfühlt. In einer Epochenkategorie kann die Siegprämie kleiner sein als die Wochenendmiete des Autos. Dort zu mieten ist damit ein garantierter Verlust, wie gut du auch fährst. Ein Fehler ist das nicht: Diese Serien sind dafür gedacht, in einem eigenen Auto gefahren zu werden, wo die Rechnung pro Rennen auf Verbrauchsmaterial und Versicherung schrumpft. Kauf das Auto einmal – **Erinnerungen** schenkt dir dein erstes –, und dieselbe Serie wird profitabel. Die Spitzenklassen der Prototypen haben aus demselben Grund dieselbe Form, und dieselbe Antwort: das Auto besitzen, oder mit einem Vertrag dorthin kommen, der es bezahlt.

Zwei weitere Dinge lassen einen einzelnen Lauf neben seinen Nachbarn aus dem Rahmen fallen. Der erste Lauf einer Saison in einer Serie trägt zusätzlich **Season entry**. Und ein Lauf über Kontinente hinweg trägt eine Zeile **Reisekosten**, die ein Vielfaches einer inländischen ausmacht.

Sieht eine Kategorie danach immer noch schief aus: Die Betriebskosten eines Autos pro Rennen werden gegen den Rest seiner Klasse gehalten. Ein ungewöhnlich teures Auto kostet im Betrieb also nicht anteilig mehr als die gewöhnlichen, gegen die es fährt. Sein Kaufpreis ist eine andere Sache und wird gegen nichts gehalten.

## Sonderevents

Ein Sonderevent zahlt seine Börse nach Zielposition. Die Zahl in der Event-Kopfzeile als **PREISGELD**, markiert mit **Sieger**, ist, was ein Sieg zahlt, und jeder Platz dahinter zahlt weniger. Fahr es noch einmal und komm weiter vorn ins Ziel, und du bekommst die Differenz; gleich oder schlechter zahlt nichts mehr. In den **Ergebnissen** landet es danach in der Zeile **Ergebnisprämie**, nicht in **Preisgeld**.

Zwei Dinge daran erwischen viele kalt.

Die Prämie wird im selben Verhältnis gekürzt wie die gewählte Renndistanz. Die Kopfzeile aktualisiert sich, während du den Regler bewegst – **50% · winner** –, und der Hinweis unter den Knöpfen sagt es klar: *Kürzere Dauer → proportional kleinere Belohnung*. Die Miete schrumpft nicht mit. Eine Miete ist ein Anteil am Fahrzeugwert und kostet gleich viel, ob du die volle Distanz fährst oder ein Viertel davon. Ein verkürzter Lauf in einem teuren Auto kann also leicht mehr kosten, als die gekürzte Prämie zahlt.

Selbst auf voller Distanz geht die Rechnung nicht immer auf. Events öffnen die ganze Fahrzeugliste zum Kauf und zur Miete, auch Material weit über der Prämie. Halte also **geschätzte Gesamtkosten des Rennens** unter den Knöpfen gegen den **PREISGELD** in der Kopfzeile, bevor du zusagst – diese Zahl sind die Kosten des Rennens, rechne den Preis auf dem Knopf **Buy** also obendrauf, wenn du kaufst. Die meisten Events tragen einen Chip **BUY & RENT −N% THIS EVENT**, und dieser Rabatt steckt schon in den Preisen, die du siehst. Besitzt du bereits etwas Passendes, ist das eigene Auto fast immer der profitable Weg hinein. Siehe [Special Events](DE-Special-Events).

## Wenn das Geld ausgeht

Pleite zu sein beendet keine Karriere. Jede Stelle, an der du dich zum Ausgeben entscheidest, verweigert lieber, als dich überziehen zu lassen.

Vor einem Rennen, das du dir nicht leisten kannst, wird der Startknopf zu **Need · Cr N** mit der genauen Zahl und tut beim Drücken nichts. Der Sponsoren-Shop markiert Karten mit **Kein Guthaben**. Die Saison-Versicherungsprämie wird übersprungen statt berechnet. Ein Angebot, dessen Buy-in du nicht decken kannst, lässt sich nicht unterschreiben. Ein Vertrag, dessen Cockpit du Lauf für Lauf bezahlst, bucht vor jedem Lauf eine Rate ab; verpasst du eine, verlierst du das Cockpit ohne Strafe. Ein Superlizenz-Test berechnet sein Startgeld wie jedes Rennen, und ihn zu gewinnen berechnet außerdem eine einmalige Gebühr, falls dein Guthaben reicht; der Sieg zählt in jedem Fall für die Lizenz. Siehe [Superlizenzen](DE-Superlicenses).

Gewarnt wirst du auch. Steht ein Rennen an, bei dem du erwartet wirst, und liegen seine Mindestkosten über deinem Guthaben, schreibt dir dein Manager: **Money check before {track}**, mit den Kosten und deinem Kontostand.

Geprüft wird an der Startlinie gegen das, was das Rennen garantiert kostet – Auto, **Race entry**, **Season entry** und **Reisekosten**, abzüglich dessen, was das Team übernimmt –, und nie gegen die Prämie. Ein schlechtes Ergebnis allein kann dir also nicht mehr abnehmen als das, und der Teilnahmeboden zahlt selbst von ganz hinten etwas. Eine Kostenart steht außerhalb dieser Prüfung: die **Deductible**, die erst feststeht, wenn das Auto beschädigt ist. Ein schwerer Unfall kann deshalb mehr kosten, als der Betrag an der Startlinie sagte, und er ist das Einzige, was dein Guthaben unter null drücken kann.

Wege wieder nach oben:

- Eine Kategorie tiefer gehen. Startgelder und Mieten in den Einstiegsserien sind ein Bruchteil dessen, was die schnellen Klassen verlangen, und das Vorrennen-Feld zeigt die Zahl, bevor du zusagst.
- Mieten statt kaufen. Eine Miete kostet einen Bruchteil eines Kaufs und bringt dich dieses Wochenende in die Startaufstellung.
- Verkauf ein Auto, das du nicht nutzt, in der **Garage**, oder eine Sponsorenkarte. Eine Karte gibt 40% von dem zurück, was du in sie gesteckt hast.
- Einen Vertrag nehmen, der das Cockpit deckt. Auf einem gedeckten oder einem Werkscockpit zeigt das Vorrennen-Feld statt einer Rechnung ein Gehalt: Du wirst fürs Antreten bezahlt, statt dafür zu zahlen. **Garage** listet genau auf, was dein aktueller Vertrag übernimmt – **seat**, **Verbrauchsmaterial**, **Reparaturen**, **Reisekosten** – und was du zahlst. Siehe [Verträge](DE-Contracts).
- Fahr die kostenlosen. Ein Tryout kostet nichts, und das Team stellt das Auto. Ersatzläufe haben auch freie Teilnahme.

## Wenn etwas nicht stimmt

- **„Mir wurde Schaden an einem Auto berechnet, das ich nie gefahren bin“** – dahinter stecken zwei getrennte Dinge. Die **Insurance premium** bei **Season end** wird für jeden Vertrag berechnet, den du beim Jahreswechsel hältst, auch für einen, den du im Transferfenster für eine noch nicht begonnene Saison unterschrieben hast. Sie kann also vor dem ersten Lauf dieses Cockpits eintreffen. Davon getrennt: Schäden aus einem neu gestarteten Versuch werden nicht berechnet. Siehst du bei einem sauber beendeten Rennen eine **Deductible**, die du dir nicht erklären kannst, steht die Abrechnungszeile dazu im Aktivitätsprotokoll.
- **„Was ist die Zeile Damages?“** – in **Ergebnisse** heißt sie **Deductible** und ist dein Anteil an der Reparaturrechnung des Wochenendes. Die Zeile **Damage** in **Includes** eines Angebots ist etwas anderes: Sie sagt, ob das Team Reparaturen zahlt. Selbst wenn ja, landet eine Selbstbeteiligung bei dir.
- **„Ich habe ein Event gewonnen und Geld verloren"** - die Börse schrumpft mit der gewählten Rennlänge; die Miete nicht. Vergleiche vor dem Start die **geschätzte Gesamtkosten des Rennens** unter den Knöpfen mit dem **PREISGELD** in der Kopfzeile und nimm lieber ein eigenes Auto.
- **„Diese Serie kostet mehr, als sie zahlt“** – Epochenkategorien fahren mit Absicht dünne Prämien und sind dafür gedacht, in einem eigenen Auto gefahren zu werden; dort zu mieten ist per Design ein Verlust. Prüfe außerdem, ob dieser Lauf der Saisonauftakt ist, der **Season entry** trägt, oder eine Reise über Kontinente, die eine große Zeile **Reisekosten** trägt.
- **„Der Stand in der Ecke passt nicht zu dem, was der Vorrennen-Bildschirm verlangt“** – die Ecke zieht innerhalb weniger Sekunden nach. Die Engine hat das Geld längst genommen; die Zahl vor dem Rennen ist die aktuelle.
- **„Derselbe Betrag steht einmal als ₡ 12,500 und einmal als Cr 12.500“** – zwei Formate, eine Währung. Am Wert hat sich nichts geändert.
- **„Kann ich ein Auto verkaufen?"** - ja, in der **Garage**, außer es ist für ein nicht abgerechnetes Rennen gemeldet, ist dein einziges Auto für einen aktiven Vertrag oder war ein Geschenk. Es bringt 40% des Bezahlten, abzüglich der gefahrenen Distanz.
- **„Ich wurde Letzter und habe trotzdem etwas bekommen“** – unter der Prämie liegt ein Boden, umso höher, je höher die Stufe der Kategorie. Ein gewertetes Ergebnis zahlt also immer etwas.
- **„Der Reifenrabatt meines Sponsors hat nichts bewirkt“** – er senkt nur eine Zeile, die dir wirklich berechnet wurde. Einem Werkscockpit werden keine Fahrzeugkosten berechnet, und eine Miete wird als die eine Zeile **Car rental (all-in)** abgerechnet, an die nur ein **Rental discount** herankommt.
- **„Ich finde nicht, wo das Geld geblieben ist“** – **Einstellungen** → **Support** → **Aktivitätsprotokoll** → **Log ansehen**. Jede Abbuchung und jede Zahlung steht dort der Reihe nach, mit dem Kontostand, der sich daraus ergibt.

## Siehe auch

- [Der Vorstartbildschirm](DE-Pre-Race)
- [Dein Ergebnis lesen](DE-Reading-Your-Results)
- [Verträge](DE-Contracts)
- [Paddock](DE-Paddock)
- [Sponsorenkarten](DE-Sponsor-Cards)
- [Der Sponsorenshop](DE-Card-Shop)
- [Garage](DE-Garage)
- [Memories](DE-Memories)
- [Special Events](DE-Special-Events)
- [Der Jahreswechsel](DE-Season-Rollover)
- [Superlizenzen](DE-Superlicenses)
- [Serien und Epochen](DE-Series-And-Eras)
- [Erfundene Strecken](DE-Fictional-Tracks)
- [Glossar](DE-Glossary)

---

[English](Money) · [Español](ES-Money) · [Português](PT-Money) · [Italiano](IT-Money) · **Deutsch** · [Français](FR-Money) · [Русский](RU-Money) · [한국어](KO-Money)

_Zero to Apex 0.8.3 - page reviewed 2026-12-22._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
