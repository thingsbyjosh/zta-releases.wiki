# Météo et format de course

Chaque course que vous lancez est écrite dans Automobilista 2 pour vous : sa longueur, sa météo, ses règles de stand, ses séances et son heure. Cette page dit ce qui est écrit, et ce qui reste à vous.

## Où se trouvent les commandes

**Settings** (les réglages), puis la ligne **Race setup**, puis **Open**. Trois blocs y vivent :

| Bloc | Ce qu'il décide |
|---|---|
| **Auto or Inherited** | Si la carrière écrit une valeur ou laisse tranquille votre propre configuration Custom Race |
| **Auto race multipliers** | L'usure des pneus et la consommation, mises à l'échelle de la longueur réelle de la course. L'interrupteur **Safety car / Full Course Yellow** occupe la dernière ligne de ce bloc |
| **Weather** | D'où vient la météo, et quels types peuvent apparaître |

La ligne sous le premier bloc en trace la frontière : *Applies to calendar races. The calibration race, contract trials and special events always use their own setup.* Ces trois-là portent leur propre format parce que, chez elles, le format est justement le sujet — voir [La course de calibration](FR-The-Calibration-Race), [La course d'essai](FR-Tryouts) et [Les événements spéciaux](FR-Special-Events). Le bloc météo est délimité par sa propre ligne, un peu plus bas. Les multiplicateurs et la voiture de sécurité, eux, ne sont bornés par rien : ils s'appliquent à toutes les courses que le mod lance pour vous.

## Auto or Inherited

Six champs, deux boutons chacun. **Auto** signifie que la carrière écrit la valeur. **Inherited** signifie qu'elle n'écrit rien : c'est donc la dernière valeur de ce champ dans Custom Race qui s'applique.

| Champ | Ce qu'écrit **Auto** |
|---|---|
| **Start time** | L'heure à laquelle la manche commence réellement |
| **Time progression** | Une accélération de l'horloge accordée à la longueur choisie |
| **Start type** | **Standing** ou **Rolling**, selon la vraie série |
| **Pit rules** | Arrêt obligatoire, ravitaillement, pneus minimum, limite de vitesse aux stands |
| **AI difficulty** | Aptitude, agressivité et erreurs, d'après vos réglages **Difficulty** |
| **Practice & qualifying** | Durée des séances, et qualifications avant chaque course |

Deux choses que cette ligne ne couvre pas. Un **Superlicense Test** (l'épreuve qui délivre la superlicence) tourne à l'IA maximale quoi que vous régliez ici. Et la météo en est délibérément absente : elle a eu une ligne ici *en plus* de son propre mode plus bas, et la ligne l'emportait en silence, si bien que choisir un mode météo ne faisait rien. Le mode est aujourd'hui la seule commande météo.

## Longueur de course

**Pre-Race** (l'écran d'avant-course) comporte une ligne **RACE LENGTH** avec six boutons : 5 %, 10 %, 25 %, 50 %, 75 %, 100 %. En dessous, en gros caractères, s'affiche la longueur que vous allez réellement parcourir — des tours, ou des minutes et des heures — avec le pourcentage en petit. Lisez le grand chiffre, pas le pourcentage : c'est lui qui vous rappelle qu'une manche de six heures à 25 % dure encore une heure et demie.

Un pourcentage qui ferait tomber la course sous trois tours ou huit minutes est grisé et dit pourquoi au survol : *< 3 laps*, *< 8 min*. 100 % n'est jamais grisé. L'app retient votre dernier choix et le repropose à la course suivante, en descendant à la plus courte longueur disponible si votre habitude passe sous le minimum autorisé ici.

Raccourcir ne vous coûte rien sur une manche de calendrier. La prime affichée sur la carte est celle de la manche, quelle que soit la distance parcourue ; le pourcentage est un réglage de confort qui comprime votre temps de jeu réel. Les événements spéciaux font exception, et ils le disent sous les boutons : **Shorter duration → proportionally smaller reward**. Sur un événement, l'affichage à côté de **RACE LENGTH** détaille aussi la répartition : la longueur que vous allez parcourir, puis **reward** et le même pourcentage.

Avec **Time progression** sur **Auto**, l'horloge en course accélère à mesure que vous raccourcissez : une course qui devait finir de nuit finit toujours de nuit.

### Quand le sélecteur est verrouillé

Un sélecteur grisé s'accompagne toujours d'une pastille dorée de verrou dans l'en-tête de **Pre-Race**. Trois d'entre elles figent la longueur :

- **ASSESSMENT: ALL FIXED** — la course d'étalonnage. Voiture, livrée et distance sont figées pour que la mesure ait un sens.
- **TRYOUT: TEAM CAR** — un essai contractuel, disputé dans la voiture de l'équipe sur la distance propre à l'essai.
- Un remplacement accepté depuis votre **Inbox** (votre messagerie) : l'équipe vous confie sa voiture pour une manche, à la distance de cette manche.

Un contrat d'usine n'en fait **pas** partie, et un événement spécial non plus. **SET BY CONTRACT** fige votre voiture et votre livrée. **CHAMPIONSHIP LIVERY** ne fige rien : la pastille signale la voiture et les couleurs avec lesquelles vous avez déjà couru dans cette série cette saison, et vous pouvez toujours en choisir d'autres ; cela vous coûte simplement quelque chose, et le bouton dit combien. Aucune des deux pastilles ne touche à la longueur. Si vous vous souvenez d'avoir signé dans une série et d'avoir perdu le sélecteur la saison suivante, c'était un bug et il est corrigé — le sélecteur de distance est à vous dans tous les baquets.

### Sprint, Feature, Endurance

Chaque carte du calendrier annonce son format à côté du circuit : **Sprint**, **Feature** ou **Endurance**. Ce n'est pas un ornement, cela modifie les règles. Une manche d'endurance reçoit un arrêt obligatoire et le ravitaillement, même là où le règlement de la catégorie interdisait de ravitailler, parce qu'une course de six heures sans arrêt n'est pas une course. Une manche sprint supprime l'arrêt obligatoire, même dans une catégorie qui en a normalement un. Une manche feature applique les règles de la catégorie sans y toucher. Certaines cartes portent aussi **(1/2 points)**, l'autre conséquence du format — voir [Championships](FR-Championships).

## Usure des pneus et carburant

**Auto race multipliers** contient deux interrupteurs, **Tyre wear** et **Fuel usage**, chacun sur **On** ou **Off**. Avec l'un sur **On**, le mod relève ce réglage sur les courses courtes pour que la stratégie garde du sens, puis remet le réglage de votre jeu une fois la course terminée.

L'échelle est liée à la distance complète de la course elle-même, pas à un étalon fixe : la distance complète et les trois quarts tournent en usure authentique, la demi-distance double, le quart quadruple, et les deux multiplicateurs s'arrêtent à x5, le cran le plus élevé que proposent les menus d'Automobilista 2. Comme l'échelle est ancrée sur la course que vous disputez, ce que vous consommez ne peut jamais dépasser un plein. Les courses très courtes sont le compromis assumé : à 5 % ou 10 %, le multiplicateur ne compense plus complètement la distance complète, mais tout ce qui est écrit reste une valeur que le jeu sait réellement appliquer.

La ligne grise sous les boutons **RACE LENGTH** donne un aperçu des deux axes pour la longueur sélectionnée, avant le lancement : de quoi préparer un réglage et un arrêt. Elle indique `x2`, `x4` et ainsi de suite là où l'échelle s'applique, **Scaling off** là où vous avez coupé l'interrupteur, et **Your setting** aux longueurs qui n'ont besoin d'aucune mise à l'échelle — cette dernière étiquette est un reste d'un ancien comportement, et ce qui tourne là, c'est l'usure authentique du jeu. À 5 % et 10 %, le chiffre des pneus sur cette ligne dépasse et affiche `x7` ; la course, elle, tourne à x5.

L'étiquette **Your setting** est celle qui piège tout le monde. Avec un interrupteur sur **On**, l'échelle de distance est toute la vérité : votre propre réglage d'Automobilista 2 ne commande que lorsque l'interrupteur est sur **Off**. Si vous aviez coupé l'usure des pneus dans le jeu et couriez des distances complètes sur des pneus neufs, c'est bien l'interrupteur sur **Off** qu'il vous faut ; le laisser sur **On** vous donnera une usure authentique.

## Météo

**Weather** ne contient qu'une commande, **Weather source**, avec trois positions.

| **Weather source** | Ce qui se passe |
|---|---|
| **Random** | Le jeu tire lui-même chaque créneau météo, indépendamment. C'est le réglage par défaut. |
| **Inherited** | Rien n'est écrit. C'est la météo de votre Custom Race qui s'applique. |
| **Your picks** | Le mod construit la météo de la séance en n'utilisant que les types que vous cochez. |

**Your picks** ouvre une grille de quatorze vignettes qui reprend les photos météo d'Automobilista 2, de sorte que chacune se reconnaît à son image : **Clear**, **Partly cloudy**, **Medium cloud**, **Mostly cloudy**, **Overcast**, **Drizzle**, **Rain**, **Storm**, **Thunderstorm**, **Mist**, **Hazy**, **Misty with rain**, **Dense fog**, **Dense fog with rain**. Une vignette cochée montre sa photo éclairée avec un carré plein ; une vignette décochée s'assombrit et son carré se vide. Vous ne pouvez pas toutes les décocher.

Seul **Your picks** vous donne une trajectoire. Le mod dessine d'abord une forme pour la séance — ça se dégrade, ça se dégage, ça reste stable, ou ça culmine puis ça se calme — puis il la parcourt à petits pas, si bien que la séance évolue comme évolue la vraie météo, au lieu de basculer du soleil à l'orage. Le brouillard est traité comme une famille à part, pas comme un nuage plus épais : une séance brumeuse reste brumeuse et peut s'épaissir jusqu'à la pluie, et de temps à autre un front arrive de nulle part. La forme stable est de loin la plus fréquente, et la pluie apparaît sans devenir la norme.

Cocher une sélection plus étroite resserre les pas, pas seulement le réservoir : avec deux types cochés seulement, ces deux-là sont voisins immédiats et la séance circule entre eux. La trajectoire appartient à la manche et à la saison, pas au moment où vous lancez : une même manche tire toujours la même forme la même année, et une autre l'année suivante.

Le nombre de changements qui tiennent dépend de la séance. Une qualification courte en reçoit un ou deux, une course d'une heure jusqu'à trois, tout ce qui dépasse deux heures en reçoit toujours quatre — et les essais, la qualification et la course ont chacun leur propre compte.

### Ce qui passe outre votre choix

Une seule manche de tout le calendrier a sa météo écrite à la main, et elle l'emporte sur les trois modes : la manche Groupe C à Silverstone en mai tourne sous un **Thunderstorm**. Les événements spéciaux, de même, gardent la météo que leur auteur leur a donnée, et l'affichent sur la carte de l'événement ainsi que sur sa ligne **Weather** avant que vous n'entriez.

### La pluie et l'IA

Quand la pluie est annoncée, l'IA porte un handicap sur le mouillé qui grandit avec l'intensité, léger sous **Drizzle**, lourd sous **Thunderstorm**. C'est ce qui empêche le plateau de tourner sous la pluie comme si la piste était sèche.

Cela a un effet de bord qu'il vaut mieux connaître. Sur **Random**, le mod ne peut pas savoir ce qui va tomber : il prépare donc le plateau à la pluie dans tous les cas. Si vous voulez l'IA à son plein rythme sur le sec, utilisez **Your picks** avec des types secs cochés. **Inherited** tranche dans l'autre sens : le mod n'écrit aucune météo, donc il n'applique aucun handicap pluie — réglez un déluge dans votre propre Custom Race et le plateau roulera dedans comme si la piste était sèche. [Difficulté et IA adaptative](FR-Difficulty-And-Adaptive-AI) traite du chiffre de difficulté lui-même.

## La voiture de sécurité

**Safety car / Full Course Yellow** a trois positions, et une nouvelle carrière démarre sur **On**.

- **On** impose la règle à toutes les courses : un drapeau jaune sur l'ensemble du circuit peut être déployé après un incident en piste.
- **Off** l'impose désactivée.
- **Inherited** n'y touche jamais : c'est ce que contient votre propre Custom Race qui s'applique.

Si des voitures de sécurité apparaissent dans des courses où vous ne les attendiez pas, c'est **On** qui fait son travail sur tout le calendrier, pas une règle propre à la manche. Passez sur **Off** pour vous en débarrasser, ou sur **Inherited** pour en décider vous-même dans le jeu. Les jaunes programmés — ceux que le jeu peut déclencher au chronomètre, sans incident — sont toujours désactivés.

L'interrupteur n'avait autrefois que deux positions, et son « No » se comportait davantage comme « n'y touche pas » que comme un vrai non. Si vous aviez fait la paix avec l'ancien, votre choix a été repris sous la forme du **On** ou du **Off** explicite que vous aviez.

## Règles de stand et départs

Chaque championnat porte ses propres règles et le mod les écrit à chaque course : départ arrêté ou lancé, arrêt obligatoire ou non, nombre de pneus à changer lors de cet arrêt, ravitaillement autorisé ou non, et limite de vitesse dans la voie des stands. Elles suivent le vrai règlement de l'époque : pas d'arrêt obligatoire en Formule 1 d'époque, une fenêtre GT qui oblige à s'arrêter mais pas à changer de gomme, et des limites de stand allant de 40 à 100 km/h selon le championnat — la limite propre au circuit l'emportant là où il en a une, ce qui explique qu'une manche urbaine puisse tourner à 60 quand les mêmes voitures roulent à 80 partout ailleurs.

Le ravitaillement est le point à surveiller. Il n'est interdit que là où il l'était vraiment — en Formule 1 de 1984 à 1993 et à partir de 2010 — et une interdiction lie aussi l'IA. Dans une longue course sous interdiction, vous pouvez réellement voir un rival immobilisé en panne sèche : c'est la règle qui fonctionne, pas un défaut. Partout ailleurs le ravitaillement est autorisé, ce qui ne coûte rien en réalisme puisque personne ne s'arrête quand aucun arrêt n'est exigé.

Une qualification précède chaque course. Sa durée suit la catégorie : dix minutes pour les karts et les voitures de club, quinze pour les tourismes et les coupes monotypes, vingt pour le GT et les monoplaces, vingt-cinq pour les stock-cars, et trente — une séance de la longueur d'une superpole — pour les prototypes et l'endurance. Les essais reçoivent une durée de la manche, mais le mod ne les active jamais : ils ne se déroulent que si vous les avez activés dans votre propre configuration de week-end, et c'est pourquoi le récapitulatif peut annoncer une durée suivie d'**if enabled**.

## Ce que vous pouvez lire avant le feu vert

Une fois la course écrite, le mod affiche un panneau **ALL SET** sur l'écran du jeu : *Your race is configured. Some of it will not show here until the race loads, so do not worry if something looks wrong: leave it and hit Start.* Prenez-le au pied de la lettre, et ne touchez pas aux réglages qu'il a préparés.

À côté, l'écran de chargement liste ce qui a été écrit, ligne par ligne : **RACE**, **RIVALS**, **AI DIFFICULTY**, **WEATHER**, **START TIME**, **START**, **PIT RULES**, **PRACTICE / QUALI**. **WEATHER** détaille la séquence en toutes lettres, avec des flèches entre les états : c'est donc là que vous découvrez ce qui vous attend — l'écran **Pre-Race** de l'app, lui, ne le dit pas. Un champ que vous avez mis sur **Inherited** affiche **Your setup** au lieu d'une valeur.

Si quelque chose n'a pas pu être appliqué, le panneau se change en **CHECK THE SETUP** — *We could not apply everything. Check this before hitting Start:* — et nomme les groupes en échec. La plupart reprennent les étiquettes de l'écran de chargement ; **CAR** et **TRACK** n'apparaissent qu'ici, parce que la voiture et le circuit sont vérifiés une fois arrivés plutôt qu'annoncés d'avance. C'est le signal qu'il faut ressortir et relancer au lieu de démarrer la course.

## Si quelque chose cloche

- **« Je n'ai coché que du temps sec et il a plu »** — vérifiez que la source est bien sur **Your picks** et non sur **Random** ou **Inherited**, et vérifiez la manche : la manche Groupe C à Silverstone est écrite en **Thunderstorm** et passe outre tous les modes, tout comme la météo propre à un événement spécial.
- **« La météo saute encore du soleil à l'orage et retour »** — vous êtes sur **Random**, le réglage par défaut, qui confie chaque créneau au jeu séparément. **Your picks** est le mode qui construit une trajectoire.
- **« J'ai choisi deux types de météo et la séance n'a jamais changé »** — c'était un vrai bug, il est corrigé. La séance circule désormais entre les types que vous avez cochés au lieu de parcourir toute l'échelle et de rester bloquée de l'autre côté d'un trou.
- **« Je ne peux plus changer la distance de course »** — cherchez la pastille dorée de verrou dans l'en-tête de **Pre-Race**. **ASSESSMENT: ALL FIXED**, **TRYOUT: TEAM CAR** et un remplacement accepté figent la longueur ; **SET BY CONTRACT** et **CHAMPIONSHIP LIVERY** ne la figent pas. Si un baquet d'usine grise le sélecteur, vous êtes sur une version antérieure au correctif.
- **« Certains pourcentages sont grisés »** — ils produiraient une course de moins de trois tours ou de moins de huit minutes. Survolez-en un et il vous dit lequel des deux.
- **« Toutes les courses sont plus longues que le réservoir »** — c'était un vrai bug : le multiplicateur se mesurait à un étalon fixe au lieu de la course en cours, si bien qu'une course de quatorze tours réclamait vingt et un tours de carburant. Il est maintenant lié à votre choix de distance, et ce que vous consommez ne peut jamais dépasser un plein. Si vous n'arrivez toujours pas au bout, lisez la ligne grise sous **RACE LENGTH** avant de lancer, ou mettez **Fuel usage** sur **Off**.
- **« L'IA est tombée en panne sèche »** — en Formule 1 de 1984 à 1993 et à partir de 2010, le ravitaillement est interdit à tout le monde, IA comprise. C'est le vrai règlement. Ailleurs, vérifiez la même ligne d'usure.
- **« Mes pneus ne s'usent jamais »** — avec **Tyre wear** sur **On**, c'est l'échelle de distance qui commande, et une course à distance complète tourne en usure authentique. Si les pneus restent neufs toute la course, l'interrupteur est sur **Off** et c'est votre propre réglage d'usure d'Automobilista 2 qui s'applique.
- **« La ligne d'usure annonce x7 mais le jeu affiche x5 »** — l'aperçu des pneus dépasse à 5 % et à 10 %. **x5** est le sommet de l'échelle du jeu, et c'est à x5 que tourne la course.
- **« La note d'usure dit Your setting mais le jeu affiche Authentic »** — la formulation de la note est un reste ; aux longueurs qui n'ont besoin d'aucune mise à l'échelle, le mod écrit l'usure authentique. Mettez l'interrupteur sur **Off** si vous voulez récupérer votre propre réglage.
- **« Il y a une voiture de sécurité à chaque course »** — **Safety car / Full Course Yellow** est sur **On** par défaut et impose la règle à tout le calendrier. **Off** la supprime, **Inherited** rend la décision à votre Custom Race.
- **« Les essais libres n'apparaissent jamais »** — le mod règle leur durée mais ne les active jamais. Activez les essais dans votre propre configuration de week-end. C'est exactement pour cela que l'écran de chargement affiche **if enabled**.
- **« La course était trois fois plus longue que prévu »** — le grand chiffre sous **RACE LENGTH** est la longueur que vous allez parcourir ; la distance complète de la série n'est plus affichée. Tout ce qui dépasse une heure se lit en heures et minutes.
- **« CHECK THE SETUP a nommé WEATHER »** — une ou plusieurs valeurs météo ne sont pas arrivées dans la séance du jeu. Ressortez de la course et relancez-la au lieu de la démarrer.
- **« Le panneau de chargement ne disparaît jamais »** — c'est un problème de Shared Memory, pas de format. Le panneau affiche alors **SHARED MEMORY OFF**, et [Se raccrocher à AMS2](FR-Linking-With-AMS2) donne le remède.

## Voir aussi

- [L'écran de préparation de course](FR-Pre-Race)
- [**Settings**](FR-Settings)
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

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
