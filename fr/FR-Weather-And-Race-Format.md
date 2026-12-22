# Météo et format de course

Chaque course que vous lancez est écrite dans Automobilista 2 pour vous : sa longueur, sa météo, ses règles de stand, ses séances et son heure. Cette page dit ce qui est écrit, et ce qui reste à vous.

## Où se trouvent les commandes

**Réglages**, puis la ligne **Réglages de course**, puis **Ouvrir**. Vous pouvez aussi changer l'usure des pneus, la consommation de carburant et la météo depuis l'écran d'avant-course, avec les trois boutons à côté de la durée de course. La météo choisie là est celle de la course ; dans un événement spécial, elle ne peut être changée que si l'événement ne la fixe pas. Trois blocs vivent dans les Réglages :

| Bloc | Ce qu'il décide |
|---|---|
| **Auto ou Hérité** | Si la carrière écrit une valeur ou laisse tranquille votre propre configuration Custom Race |
| **Multiplicateurs automatiques** | L'usure des pneus et la consommation, mises à l'échelle de la longueur réelle de la course. L'interrupteur **Safety car / Full Course Yellow** occupe la dernière ligne de ce bloc |
| **Météo** | D'où vient la météo, et quels types peuvent apparaître |

La ligne sous le premier bloc en trace la frontière : *Applies to calendar races. The calibration race, contract trials and special events always use their own setup.* Ces trois-là portent leur propre format parce que, chez elles, le format est justement le sujet — voir [La course de calibration](FR-The-Calibration-Race), [La course d'essai](FR-Tryouts) et [Les événements spéciaux](FR-Special-Events). Le bloc météo est délimité par sa propre ligne, un peu plus bas. Les multiplicateurs et la voiture de sécurité, eux, ne sont bornés par rien : ils s'appliquent à toutes les courses que le mod lance pour vous.

## Auto or Inherited

Six champs, deux boutons chacun. **Auto** signifie que la carrière écrit la valeur. **Hérité** signifie qu'elle n'écrit rien : c'est donc la dernière valeur de ce champ dans Custom Race qui s'applique.

| Champ | Ce qu'écrit **Auto** |
|---|---|
| **Heure de départ** | L'heure à laquelle la manche commence réellement |
| **Progression du temps** | Une accélération de l'horloge accordée à la longueur choisie |
| **Type de départ** | **Standing** ou **Rolling**, selon la vraie série |
| **Règles de pit stop** | Arrêt obligatoire, ravitaillement, pneus minimum, limite de vitesse aux stands |
| **Difficulté de l'IA** | Aptitude, agressivité et erreurs, d'après vos réglages **Difficulté** |
| **Essais et qualifications** | Durée des séances, et qualifications avant chaque course |

Deux choses que la ligne ne couvre pas. Un **TEST DE SUPERLICENCE** se court avec l'IA au maximum quel que soit votre réglage ici. Les essais et qualifications se déroulent aussi en temps réel quand la course utilise le temps accéléré, ils n'héritent donc jamais du multiplicateur d'une course précédente. Et la météo est volontairement absente : elle avait une ligne ici *et* son propre mode plus bas, et la ligne l'emportait en silence, si bien que choisir un mode météo ne faisait rien. Le mode est désormais le seul contrôle de la météo.

## Longueur de course

**Pre-Race** (l'écran d'avant-course) comporte une ligne **DURÉE DE COURSE** avec six boutons : 5 %, 10 %, 25 %, 50 %, 75 %, 100 %. En dessous, en gros caractères, s'affiche la longueur que vous allez réellement parcourir — des tours, ou des minutes et des heures — avec le pourcentage en petit. Lisez le grand chiffre, pas le pourcentage : c'est lui qui vous rappelle qu'une manche de six heures à 25 % dure encore une heure et demie.

Un pourcentage qui ferait tomber la course sous trois tours ou huit minutes est grisé et dit pourquoi au survol : *< 3 laps*, *< 8 min*. 100 % n'est jamais grisé. L'app retient votre dernier choix et le repropose à la course suivante, en descendant à la plus courte longueur disponible si votre habitude passe sous le minimum autorisé ici.

Raccourcir ne vous coûte rien sur une manche de calendrier. La prime affichée sur la carte est celle de la manche, quelle que soit la distance parcourue ; le pourcentage est un réglage de confort qui comprime votre temps de jeu réel. Les événements spéciaux font exception, et ils le disent sous les boutons : **Durée plus courte → récompense proportionnellement réduite**. Sur un événement, l'affichage à côté de **DURÉE DE COURSE** détaille aussi la répartition : la longueur que vous allez parcourir, puis **récompense** et le même pourcentage.

Avec **Progression du temps** sur **Auto**, l'horloge en course accélère à mesure que vous raccourcissez : une course qui devait finir de nuit finit toujours de nuit.

### Quand le sélecteur est verrouillé

Un sélecteur grisé s'accompagne toujours d'une pastille dorée de verrou dans l'en-tête de **Pre-Race**. Trois d'entre elles figent la longueur :

- **ASSESSMENT: ALL FIXED** — la course d'étalonnage. Voiture, livrée et distance sont figées pour que la mesure ait un sens.
- **TRYOUT: TEAM CAR** — un tryout gratuit, couru dans la voiture de l'équipe sur la distance propre à l'essai.
- Un remplacement accepté depuis votre **Messages** (votre messagerie) : l'équipe vous confie sa voiture pour une manche, à la distance de cette manche.

Un contrat d'usine n'en fait **pas** partie, et un événement spécial non plus. **SET BY CONTRACT** fige votre voiture et votre livrée. **LIVRÉE DU CHAMPIONNAT** ne fige rien : la pastille signale la voiture et les couleurs avec lesquelles vous avez déjà couru dans cette série cette saison, et vous pouvez toujours en choisir d'autres ; cela vous coûte simplement quelque chose, et le bouton dit combien. Aucune des deux pastilles ne touche à la longueur. Si vous vous souvenez d'avoir signé dans une série et d'avoir perdu le sélecteur la saison suivante, c'était un bug et il est corrigé — le sélecteur de distance est à vous dans tous les baquets.

### Sprint, Feature, Endurance

Chaque carte du calendrier annonce son format à côté du circuit : **Sprint**, **Feature** ou **Endurance**. Ce n'est pas un ornement, cela modifie les règles. Une manche d'endurance reçoit un arrêt obligatoire et le ravitaillement, même là où le règlement de la catégorie interdisait de ravitailler, parce qu'une course de six heures sans arrêt n'est pas une course. Une manche sprint supprime l'arrêt obligatoire, même dans une catégorie qui en a normalement un. Une manche feature applique les règles de la catégorie sans y toucher. Certaines cartes portent aussi **(demi-points)**, l'autre conséquence du format — voir [Championships](FR-Championships).

## Usure des pneus et carburant

Les **Multiplicateurs automatiques** ont deux interrupteurs, **Usure des pneus** et **Consommation carburant**, chacun sur **Oui** ou **Hérité**. Sur **Oui**, le mod relève ce réglage sur les courses plus courtes pour que la stratégie compte encore, et remet votre propre réglage de jeu à la fin de la course.

L'échelle est liée à la distance complète de la course elle-même, pas à un étalon fixe : la distance complète et les trois quarts tournent en usure authentique, la demi-distance double, le quart quadruple, et les deux multiplicateurs s'arrêtent à x5, le cran le plus élevé que proposent les menus d'Automobilista 2. Comme l'échelle est ancrée sur la course que vous disputez, ce que vous consommez ne peut jamais dépasser un plein. Les courses très courtes sont le compromis assumé : à 5 % ou 10 %, le multiplicateur ne compense plus complètement la distance complète, mais tout ce qui est écrit reste une valeur que le jeu sait réellement appliquer.

La ligne grise sous les boutons de **Durée de course** donne un aperçu des deux axes pour la durée choisie, avant de lancer, pour préparer un réglage et un arrêt. Elle affiche `x2`, `x4` et ainsi de suite quand elle met à l'échelle, **Hérité** quand vous avez mis cette ligne sur **Hérité**, et **Your setting** aux durées qui n'exigent aucune mise à l'échelle — cette dernière étiquette est un reste d'un ancien comportement, et ce qui tourne là est l'usure authentique du jeu. À 5% et 10%, le chiffre des pneus de cette ligne dépasse et affiche `x7` ; la course se court à x5.

L'étiquette **Your setting** est celle qui piège les gens. Avec un interrupteur sur **Oui**, l'échelle de distance est toute la vérité : votre réglage de jeu Automobilista 2 ne s'applique que tant que la ligne est sur **Hérité**. Si vous aviez désactivé l'usure des pneus dans le jeu et couriez des courses complètes sur des pneus verts, mettre la ligne sur **Hérité** est ce qu'il vous faut ; la laisser activée vous donnera l'usure authentique.

## Météo

**Météo** ne contient qu'une commande, **Source météo**, avec trois positions.

| **Source météo** | Ce qui se passe |
|---|---|
| **Aléatoire** | Le jeu tire lui-même chaque créneau météo, indépendamment. C'est le réglage par défaut. |
| **Hérité** | Rien n'est écrit. C'est la météo de votre Custom Race qui s'applique. |
| **Tes choix** | Le mod construit la météo de la séance en n'utilisant que les types que vous cochez. |

**Tes choix** ouvre une grille de quatorze vignettes qui reprend les photos météo d'Automobilista 2, de sorte que chacune se reconnaît à son image : **Effacer**, **Partiellement nuageux**, **Moyennement nuageux**, **Très nuageux**, **Couvert**, **Bruine**, **Rain**, **Tempête**, **Orage**, **Brume**, **Brumeux**, **Brume et pluie**, **Brouillard dense**, **Brouillard dense et pluie**. Une vignette cochée montre sa photo éclairée avec un carré plein ; une vignette décochée s'assombrit et son carré se vide. Vous ne pouvez pas toutes les décocher.

Seul **Tes choix** vous donne une trajectoire. Le mod dessine d'abord une forme pour la séance — ça se dégrade, ça se dégage, ça reste stable, ou ça culmine puis ça se calme — puis il la parcourt à petits pas, si bien que la séance évolue comme évolue la vraie météo, au lieu de basculer du soleil à l'orage. Le brouillard est traité comme une famille à part, pas comme un nuage plus épais : une séance brumeuse reste brumeuse et peut s'épaissir jusqu'à la pluie, et de temps à autre un front arrive de nulle part. La forme stable est de loin la plus fréquente, et la pluie apparaît sans devenir la norme.

Cocher une sélection plus étroite resserre les pas, pas seulement le réservoir : avec deux types cochés seulement, ces deux-là sont voisins immédiats et la séance circule entre eux. La trajectoire appartient à la manche et à la saison, pas au moment où vous lancez : une même manche tire toujours la même forme la même année, et une autre l'année suivante.

Le nombre de changements qui tiennent dépend de la séance. Une qualification courte en reçoit un ou deux, une course d'une heure jusqu'à trois, tout ce qui dépasse deux heures en reçoit toujours quatre — et les essais, la qualification et la course ont chacun leur propre compte.

### Ce qui passe outre votre choix

Une seule manche de tout le calendrier a sa météo écrite à la main, et elle l'emporte sur les trois modes : la manche Groupe C à Silverstone en mai tourne sous un **Orage**. Les événements spéciaux, de même, gardent la météo que leur auteur leur a donnée, et l'affichent sur la carte de l'événement ainsi que sur sa ligne **Météo** avant que vous n'entriez.

### La pluie et l'IA

La pluie ne ralentit pas le plateau par un handicap général : l'aptitude au mouillé de l'IA du jeu reste à 100%, et la différence entre pilotes sous la pluie vient de l'aptitude au mouillé de chacun. Il y a un seul nombre de difficulté par catégorie, pluie comprise ; par forte pluie, TSI Cup et le karting tiennent compte de la façon très différente dont l'IA y roule. [Difficulté et IA adaptative](FR-Difficulty-And-Adaptive-AI) traite du nombre de difficulté lui-même.

## La voiture de sécurité

**Safety car / Full Course Yellow** a trois positions, et une nouvelle carrière démarre sur **Oui**.

- **Oui** impose la règle à toutes les courses : un drapeau jaune sur l'ensemble du circuit peut être déployé après un incident en piste.
- **Non** l'impose désactivée.
- **Hérité** n'y touche jamais : c'est ce que contient votre propre Custom Race qui s'applique.

Si des voitures de sécurité apparaissent dans des courses où vous ne les attendiez pas, c'est **Oui** qui fait son travail sur tout le calendrier, pas une règle propre à la manche. Passez sur **Non** pour vous en débarrasser, ou sur **Hérité** pour en décider vous-même dans le jeu. Les jaunes programmés — ceux que le jeu peut déclencher au chronomètre, sans incident — sont toujours désactivés.

L'interrupteur n'avait autrefois que deux positions, et son « No » se comportait davantage comme « n'y touche pas » que comme un vrai non. Si vous aviez fait la paix avec l'ancien, votre choix a été repris sous la forme du **Oui** ou du **Non** explicite que vous aviez.

## Règles de stand et départs

Chaque championnat porte ses propres règles et le mod les écrit à chaque course : départ arrêté ou lancé, arrêt obligatoire ou non, nombre de pneus à changer lors de cet arrêt, ravitaillement autorisé ou non, et limite de vitesse dans la voie des stands. Elles suivent le vrai règlement de l'époque : pas d'arrêt obligatoire en Formule 1 d'époque, une fenêtre GT qui oblige à s'arrêter mais pas à changer de gomme, et des limites de stand allant de 40 à 100 km/h selon le championnat — la limite propre au circuit l'emportant là où il en a une, ce qui explique qu'une manche urbaine puisse tourner à 60 quand les mêmes voitures roulent à 80 partout ailleurs.

Le ravitaillement est le point à surveiller. Il n'est interdit que là où il l'était vraiment — en Formule 1 de 1984 à 1993 et à partir de 2010 — et une interdiction lie aussi l'IA. Dans une longue course sous interdiction, vous pouvez réellement voir un rival immobilisé en panne sèche : c'est la règle qui fonctionne, pas un défaut. Partout ailleurs le ravitaillement est autorisé, ce qui ne coûte rien en réalisme puisque personne ne s'arrête quand aucun arrêt n'est exigé.

Une qualification précède chaque course. Sa durée suit la catégorie : dix minutes pour les karts et les voitures de club, quinze pour les tourismes et les coupes monotypes, vingt pour le GT et les monoplaces, vingt-cinq pour les stock-cars, et trente — une séance de la longueur d'une superpole — pour les prototypes et l'endurance. Les essais reçoivent une durée de la manche, mais le mod ne les active jamais : ils ne se déroulent que si vous les avez activés dans votre propre configuration de week-end, et c'est pourquoi le récapitulatif peut annoncer une durée suivie de **si activée**.

## Ce que vous pouvez lire avant le feu vert

Une fois la course écrite, le mod affiche un panneau **ALL SET** sur l'écran du jeu : *Your race is configured. Some of it will not show here until the race loads, so do not worry if something looks wrong: leave it and hit Start.* Prenez-le au pied de la lettre, et ne touchez pas aux réglages qu'il a préparés.

À côté, l'écran de chargement liste ce qui a été écrit, ligne par ligne : **Course**, **RIVALS**, **AI DIFFICULTY**, **WEATHER**, **START TIME**, **START**, **PIT RULES**, **PRACTICE / QUALI**. **WEATHER** détaille la séquence en toutes lettres, avec des flèches entre les états : c'est donc là que vous découvrez ce qui vous attend — l'écran **Pre-Race** de l'app, lui, ne le dit pas. Un champ que vous avez mis sur **Hérité** affiche **Your setup** au lieu d'une valeur.

Si quelque chose n'a pas pu être appliqué, le panneau se change en **CHECK THE SETUP** — *We could not apply everything. Check this before hitting Start:* — et nomme les groupes en échec. La plupart reprennent les étiquettes de l'écran de chargement ; **CAR** et **TRACK** n'apparaissent qu'ici, parce que la voiture et le circuit sont vérifiés une fois arrivés plutôt qu'annoncés d'avance. C'est le signal qu'il faut ressortir et relancer au lieu de démarrer la course.

## Si quelque chose cloche

- **« Mist et Haze semblaient inversés »** — c'était un bug (nom et image étaient à l'envers), corrigé dans la 0.8.3.
- **« Je n'ai coché que du temps sec et il a plu »** — vérifiez que la source est bien sur **Tes choix** et non sur **Aléatoire** ou **Hérité**, et vérifiez la manche : la manche Groupe C à Silverstone est écrite en **Orage** et passe outre tous les modes, tout comme la météo propre à un événement spécial.
- **« La météo saute encore du soleil à l'orage et retour »** — vous êtes sur **Aléatoire**, le réglage par défaut, qui confie chaque créneau au jeu séparément. **Tes choix** est le mode qui construit une trajectoire.
- **« J'ai choisi deux types de météo et la séance n'a jamais changé »** — c'était un vrai bug, il est corrigé. La séance circule désormais entre les types que vous avez cochés au lieu de parcourir toute l'échelle et de rester bloquée de l'autre côté d'un trou.
- **« Je ne peux plus changer la distance de course »** — cherchez la pastille dorée de verrou dans l'en-tête de **Pre-Race**. **ASSESSMENT: ALL FIXED**, **TRYOUT: TEAM CAR** et un remplacement accepté figent la longueur ; **SET BY CONTRACT** et **LIVRÉE DU CHAMPIONNAT** ne la figent pas. Si un baquet d'usine grise le sélecteur, vous êtes sur une version antérieure au correctif.
- **« Certains pourcentages sont grisés »** — ils produiraient une course de moins de trois tours ou de moins de huit minutes. Survolez-en un et il vous dit lequel des deux.
- **« Chaque course est plus longue que le réservoir »** — c'était un vrai bug : le multiplicateur mesurait contre une référence fixe au lieu de la course en cours, si bien qu'une course de quatorze tours demandait le carburant de vingt et un. Il est désormais lié à votre choix de distance, et ce que vous consommez ne peut jamais dépasser un réservoir. Si vous ne pouvez toujours pas tenir la distance, lisez la ligne grise sous **Durée de course** avant de lancer, ou mettez **Consommation carburant** sur **Hérité**.
- **« L'IA est tombée en panne sèche »** — en Formule 1 de 1984 à 1993 et à partir de 2010, le ravitaillement est interdit à tout le monde, IA comprise. C'est le vrai règlement. Ailleurs, vérifiez la même ligne d'usure.
- **« Mes pneus ne s'usent jamais »** — avec **Usure des pneus** sur **Oui**, l'échelle de distance s'applique et une course complète a une usure authentique. Si les pneus restent verts toute la course, la ligne est sur **Hérité** et c'est votre propre réglage d'usure Automobilista 2 qui s'applique.
- **« La ligne d'usure annonce x7 mais le jeu affiche x5 »** — l'aperçu des pneus dépasse à 5 % et à 10 %. **x5** est le sommet de l'échelle du jeu, et c'est à x5 que tourne la course.
- **« La note d'usure dit Your setting mais le jeu montre Authentic »** — le libellé de la note est un reste ; aux durées qui n'exigent aucune mise à l'échelle, le mod écrit une usure authentique. Mettez la ligne sur **Hérité** si vous voulez retrouver votre réglage.
- **« Il y a une voiture de sécurité à chaque course »** — **Safety car / Full Course Yellow** est sur **Oui** par défaut et impose la règle à tout le calendrier. **Non** la supprime, **Hérité** rend la décision à votre Custom Race.
- **« Les essais libres n'apparaissent jamais »** — le mod règle leur durée mais ne les active jamais. Activez les essais dans votre propre configuration de week-end. C'est exactement pour cela que l'écran de chargement affiche ** si activée**.
- **« La course était trois fois plus longue que prévu »** — le grand chiffre sous **DURÉE DE COURSE** est la longueur que vous allez parcourir ; la distance complète de la série n'est plus affichée. Tout ce qui dépasse une heure se lit en heures et minutes.
- **« CHECK THE SETUP a nommé WEATHER »** — une ou plusieurs valeurs météo ne sont pas arrivées dans la séance du jeu. Ressortez de la course et relancez-la au lieu de la démarrer.
- **« Le panneau de chargement ne disparaît jamais »** — c'est un problème de Shared Memory, pas de format. Le panneau affiche alors **SHARED MEMORY OFF**, et [Se raccrocher à AMS2](FR-Linking-With-AMS2) donne le remède.

## Voir aussi

- [L'écran de préparation de course](FR-Pre-Race)
- [Réglages](FR-Settings)
- [Race](FR-Race)
- [Difficulté et IA adaptative](FR-Difficulty-And-Adaptive-AI)
- [Les événements spéciaux](FR-Special-Events)
- [Séries et époques](FR-Series-And-Eras)
- [Championships](FR-Championships)
- [La course de calibration](FR-The-Calibration-Race)
- [La course d'essai](FR-Tryouts)
- [Votre première course, du début à la fin](FR-Your-First-Race-Start-To-Finish)
- [Se raccrocher à AMS2](FR-Linking-With-AMS2)
- [Glossaire](FR-Glossary)

---

[English](Weather-And-Race-Format) · [Español](ES-Weather-And-Race-Format) · [Português](PT-Weather-And-Race-Format) · [Italiano](IT-Weather-And-Race-Format) · [Deutsch](DE-Weather-And-Race-Format) · **Français** · [Русский](RU-Weather-And-Race-Format) · [한국어](KO-Weather-And-Race-Format)

_Zero to Apex 0.8.3 - page reviewed 2026-12-22._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
