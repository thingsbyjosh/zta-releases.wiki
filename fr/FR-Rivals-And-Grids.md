# Rivaux et grilles

Qui s'aligne avec vous, combien ils sont, à quelle vitesse ils vont et comment ils courent.

## La grille est écrite avant que le jeu démarre

Chaque catégorie que fait tourner la carrière a son propre plateau de pilotes nommés. L'app écrit ces plateaux dans `UserData\CustomAIDrivers`, à l'intérieur de votre dossier Automobilista 2, chaque fois que vous appuyez sur **Play** (lancer), juste avant que Steam n'ouvre le jeu.

Automobilista 2 lit ce dossier une seule fois, pendant le chargement, et n'y revient jamais. Presque tout le reste de cette page découle de ce seul fait. Une signature, une retraite, une nouvelle limite de voitures ou un changement de profil de carrière arrivent en piste au lancement suivant, pas à la course suivante.

Quand l'app sait que les plateaux en piste ont pris du retard, elle le dit dans la barre du haut : **The grids on track are out of date** — *Drivers have changed seats since AMS2 started. The game only reads the grids when it launches, so restart it to race against the new line-ups* — avec un bouton **Restart AMS2 now**. Elle ne le propose jamais pendant une course déjà lancée.

## Qui se trouve en piste

Trois sortes de pilotes se partagent votre grille.

**Le vrai plateau de la série.** Les gens qui ont réellement couru ce championnat, avec leur nom et leur drapeau. Dans les saisons livrées avec un plateau figé — historiques comme modernes —, chaque pilote garde aussi son numéro et sa livrée toute l'année : la voiture à côté de vous ne change donc pas de couleur d'une manche à l'autre. Ces plateaux sont rangés dans l'ordre du classement final de la vraie saison, si bien que lorsqu'une grille doit être rognée, les pilotes écartés sont ceux qui avaient terminé le plus bas cette année-là. Les noms d'équipes sont ceux qu'Automobilista 2 emploie pour ces voitures, pas la marque du monde réel.

**La génération qui grandit avec vous.** Des pilotes inventés débutent en karting la même année que vous et montent aussi haut que leur propre plafond le permet. Certains atteignent le sommet avec vous ; d'autres calent dans les petites coupes et disparaissent. Quatre d'entre eux vous suivent de série en série et vous écrivent dans **Inbox** (votre messagerie) : Lucia Vega, Kenji Mori, Thiago Rocha et Amara Diallo. Lucia ne court que les séries modernes : une saison d'époque ne la mettra donc pas devant vous. Leur talent est inné et ne grandit pas avec les années — ce qui grandit, c'est leur notoriété. Ils vieillissent et prennent leur retraite en même temps que vous.

**Les pilotes que le monde invente.** Les baquets libérés par les retraites et les promotions sont remplis par le bas avec des débutants de dix-sept à vingt-deux ans. Leurs noms sont recomposés à partir de prénoms et de noms réels de la même nationalité que les gens qui courent déjà dans cette série : une série brésilienne produit donc des débutants brésiliens plutôt qu'un nom tiré au hasard.

Vous pouvez lire tout ce petit monde sans rien lancer. **Paddock** (le paddock) montre qui pilote où et jusqu'à quand, et quels baquets sont libres. **Times** (les temps) conserve la grille complète et les temps au tour de chaque course que vous avez disputée. **Championships** (les championnats) tient le tableau. **Profile** (votre fiche) affiche vos rivaux les plus proches avec le face-à-face, et le classement mondial.

## Noms, drapeaux et numéros

Chaque pilote entre dans le jeu avec un nom et un code de pays. Automobilista 2 jette sans un mot un code qu'il ne reconnaît pas, et le pilote court alors sous le mauvais drapeau. Chaque pays est donc vérifié avant l'écriture d'une grille, et les variantes d'orthographe courantes sont converties vers le code que le jeu comprend.

Le classement affiché à côté du nom d'un rival dans **Profile** et dans le classement mondial est sur la même échelle que le vôtre. Une étiquette à garder en tête pendant la lecture : le coin en haut à droite affiche **REP** suivi d'un nombre à quatre chiffres, et ce nombre est votre Rating, pas vos points de réputation. L'étiquette est mal placée, et elle sera corrigée. Vos points de réputation sont le petit nombre de **Market** (le marché), sous **REPUTATION** — voir [Glossaire](FR-Glossary).

Si l'app vous montre un jour un code là où devrait figurer un nom, c'est un pilote inventé par le monde pour occuper un baquet vide, et la fabrication de son nom a échoué. Ces pilotes n'existent qu'à partir de votre deuxième saison, une fois les retraites commencées, et c'est pourquoi personne ne voit cela la première année. Cela vaut la peine d'être signalé : voir [Signaler un bug](FR-Reporting-A-Bug).

## Combien de voitures

Chaque catégorie court à la taille du championnat qu'elle représente, et un seul nombre en décide : les baquets demandés par la course et les pilotes écrits dans le fichier de grille sont toujours en même quantité. Cela compte plus qu'il n'y paraît. Trop peu de noms, et le jeu complète la grille avec ses propres IA génériques. Trop de noms, et c'est le jeu qui choisit lesquels des nôtres roulent, différemment d'une manche à l'autre : le championnat ne serait plus disputé par les mêmes gens toute la saison.

Deux choses rognent ce nombre. Une catégorie ne peut pas aligner plus de voitures qu'elle n'a de livrées — impossible d'engager une voiture que personne n'a peinte — ni plus que les gens disponibles pour s'y asseoir : une catégorie dont le championnat est énorme peut donc quand même courir avec un plateau réduit.

L'écran d'avant-course vous donne la réponse avant de partir : **Grid** et le nombre, sur la même ligne que le nom du circuit. Chaque carte de course de l'onglet **Race** (les courses) le porte aussi.

**Settings** (les réglages) → **Performance** → **Most cars on track** est à vous, et c'est un réglage qui parle de votre PC plutôt que de course : **No limit**, 32, 24, 20 ou 16. *Bigger grids are trimmed to this number. Smaller ones are left alone, and a multiclass weekend shares the limit between its classes.* Il prend effet au lancement suivant : après l'avoir changé, la note passe à l'ambre et le dit, en vous invitant à redémarrer le jeu s'il est ouvert.

Un week-end multiclasse compte pour une seule réunion, pas pour plusieurs championnats empilés : le total est celui de la réunion, réparti à parts égales entre les catégories présentes, et la catégorie qui peut aligner le moins de voitures plafonne la part de tout le monde. Avec une poignée de baquets par catégorie dans une réunion à quatre catégories, tous les habitués ne courent pas toutes les manches. C'est l'endurance.

Un baquet de la grille est le vôtre. Quand vous signez pour une équipe, vous prenez l'une de ses voitures, et le pilote qui l'occupait cesse donc de la piloter : votre livrée est échangée contre une livrée libre, ce qui garde le plateau complet. Si rien n'est libre, tout reste en l'état, parce qu'un emplacement vide est rempli par une IA générique et que c'est pire.

## À quelle vitesse ils vont

Deux choses distinctes décident de la forme d'un plateau. La catégorie décide de sa largeur ; les pilotes décident de l'ordre à l'intérieur.

Chaque catégorie a son propre étalement — l'écart au tour entre la dernière voiture et la première. Une école monotype de débutants arrive en file indienne ; un plateau professionnel arrive pare-chocs contre pare-chocs. La grille est distribuée dans cette fenêtre par position : l'as en haut, le milieu de tableau au vrai milieu de la catégorie, le dernier sur le plancher de la catégorie. L'état de votre monde décide qui occupe quelle place, jamais de la lenteur du plateau : une grille de débutants offre donc le même combat sur une sauvegarde de cinq saisons que le premier jour.

La voiture compte aussi, et la voiture appartient à l'équipe, pas au pilote. Les deux voitures d'une équipe portent exactement le même matériel : votre coéquipier ne peut donc pas avoir la meilleure, et un pilote moyen dans une bonne voiture termine devant un meilleur pilote dans une mauvaise. Dans une série monotype — Carrera Cup, les Caterham, ARC Camaro —, cette différence est nulle par définition : toutes les voitures sont identiques et seul le pilote les sépare. Dans une époque à constructeurs libres, l'écart est énorme et les bonnes et les mauvaises voitures partagent la même grille. La fiabilité suit le même axe : la fréquence des abandons dépend donc de ce que pilote le plateau.

Par-dessus tout cela se pose le chiffre de difficulté, et c'est lui qui déplace tout d'un coup : montez-le et le plateau entier est plus rapide et plus serré, baissez-le et la même grille s'étire. Ce chiffre vit dans **Settings** → **Difficulty** — voir [Difficulté et IA adaptative](FR-Difficulty-And-Adaptive-AI).

## Comment ils courent

Les rivaux ne sont pas un même pilote recopié tout au long de la grille. Chacun porte son agressivité, sa défense, sa régularité, sa fréquence d'erreurs, ses départs, son rythme sur le mouillé, son soin des pneus, sa cible de carburant et le tour où il passe aux pneus pluie. Ces deux dernières valeurs sont ce qui empêche tout le plateau de rentrer au stand au même tour et de chausser la pluie au même tour.

**Settings** → **AI aggression** — *How hard rivals attack and defend* — propose **Auto**, **Low**, **Medium**, **High** et **Max**, avec sa propre note : *Auto scales with your career phase (the higher you climb, the harder the racing). A fixed value applies to every race; gate qualifiers always run at maximum.*

Ce que fait ce réglage mérite d'être compris, parce qu'il prend beaucoup de monde à contre-pied. C'est l'agressivité globale du jeu, et le jeu s'en sert pour redistribuer l'agressivité que porte chaque pilote — pas pour couper l'attaque. Au-dessus de **Medium**, cette redistribution aplatit tout le monde : à **Max**, tous les rivaux finissent également agressifs et le caractère écrit dans la grille cesse d'exister. **Medium** est le seul réglage qui conserve toute l'amplitude, et c'est pour cela qu'**Auto** ne va jamais au-delà.

En dessous de tout cela, aucun rival n'est écrit avec une agressivité nulle, et c'est volontaire. Un plateau qui n'attaque jamais est une procession, et une attaque timide associée à une défense obstinée est exactement la combinaison qui rend une course impossible à dépasser. **Low** vous achète donc une grille plus calme, pas une grille passive, et quelqu'un viendra quand même à l'intérieur.

Les plongeons viennent aussi des erreurs, qui sont un curseur à part et que l'app règle pour vous : au maximum dans les catégories inférieures, un cran en dessous au niveau élite. C'est délibéré : un rival qui ne bloque jamais une roue ne court pas vraiment. Ce que vous réglez dans les menus d'Automobilista 2 ne survit pas, puisque la course est reconstruite au lancement. Si vous préférez garder vos propres valeurs, mettez la ligne **AI difficulty** de **Settings** → **Race setup** → **Auto or Inherited** sur **Inherited** : *Auto: skill, aggression and mistakes come from your Difficulty settings above. Inherited: the AI strength you have set in the game applies. Gate qualifiers still force maximum AI.*

Les drapeaux bleus suivent la voiture. Les monoplaces laissent passer plus tôt une voiture qui vient les doubler d'un tour que les voitures fermées. Dans un week-end multiclasse, la catégorie lente ne cède pas du tout : elle tient sa trajectoire. Avec la catégorie rapide qui arrive sans arrêt, une catégorie lente qui s'écarte à chaque fois finit toute seule dans le bac à graviers.

## Carburant, pneus et arrêts au stand pour l'IA

L'IA vit sous les mêmes multiplicateurs d'usure et de consommation que vous. **Settings** → **Race setup** contient **Auto race multipliers** — *Scale tyre wear and fuel use to each race's length*. Ce réglage augmente **Tyre wear** et **Fuel usage** sur les courses courtes pour que la stratégie garde du sens, puis remet votre réglage global après chaque course.

Le ravitaillement n'est interdit que là où le vrai règlement l'interdisait. La raison est brutale : interdire le ravitaillement est une règle dure qui lie aussi l'IA, et un rival en panne sèche s'arrête tout simplement en piste. Partout ailleurs il est autorisé, ce qui n'oblige personne à s'arrêter — un sprint sans arrêt obligatoire voit toujours personne entrer aux stands. L'existence d'un arrêt obligatoire, le nombre de pneus à changer et la limite de vitesse aux stands viennent de la série et du format de la manche : une manche d'endurance ajoute toujours l'arrêt et autorise le ravitaillement, un sprint supprime l'arrêt obligatoire. L'écran d'avant-course liste ce qui s'applique avant de partir — voir [Météo et format de course](FR-Weather-And-Race-Format).

## Vos propres fichiers Custom AI

Si vous aviez déjà des fichiers dans `UserData\CustomAIDrivers`, l'app ne les détruit pas. La première fois qu'elle touche un emplacement, elle met votre fichier de côté et le conserve ; ensuite, elle n'écrase plus que les siens. Un emplacement qui était vide est marqué comme nôtre, si bien qu'un fichier que nous avons écrit ne peut jamais se faire passer pour votre original. Si la sauvegarde ne peut pas être faite, rien n'est écrit du tout pour cette catégorie — une catégorie sans notre grille vaut mieux que vous sans votre fichier.

**Restore originals** annule tout cela. Le bouton se trouve dans le pied de l'écran **Play**, à côté de l'interrupteur **Low RAM (experimental)**. Survolez-le et l'infobulle dit exactement ce qu'il fait : *The career mod writes its own AI grids to UserData\CustomAIDrivers, backing up any file you already had. This restores your originals and removes the mod's files. Close AMS2 first; the mod will rewrite its grids next time you play.*

Il demande deux appuis : le bouton, puis **Confirm restore**. Automobilista 2 doit être fermé. Si le jeu tourne, vous obtenez *Close Automobilista 2 first — its files are in use while the game runs* et rien n'est touché ; et si l'app n'arrive pas à déterminer si le jeu tourne, elle refuse de la même manière plutôt que de deviner. Quand l'opération passe, elle indique combien de vos fichiers sont revenus et combien des nôtres ont été retirés.

Deux choses surprennent à son sujet. La restauration ne tient que jusqu'au lancement suivant : appuyer sur **Play** réécrit les grilles, puisque c'est cela, préparer votre course. Et elle ne touche que les emplacements portant notre marque — un fichier de ce dossier que nous n'avons jamais écrit n'est jamais supprimé. Pour être définitivement débarrassé de ces grilles, désinstallez : voir [Mise à jour et désinstallation](FR-Updating-And-Uninstalling).

Un pack de livrées qui contient aussi des pilotes IA est traité de la même façon. Installez-le depuis **Skins** et seules les livrées entrent : *This pack also bundles AI drivers — only the skins are installed; your career manages the drivers.*

## Quand le jeu jette discrètement la grille

Automobilista 2 rattache chaque pilote à une voiture par le nom de la livrée. Si ce nom ne correspond pas à une livrée réellement installée, le jeu jette l'entrée entière de cette voiture et y place l'un de ses propres pilotes, avec des aptitudes par défaut. Ni erreur ni avertissement : la course se déroule, et tout ce que vous remarquez, c'est que l'IA a un comportement bizarre.

Il y a deux causes, et elles demandent des remèdes différents.

| Ce qui s'est passé | Que faire |
|---|---|
| Un pack de livrées a renommé les livrées visées par la grille | Retirez ou désactivez le pack, relancez depuis l'app et redémarrez Automobilista 2 |
| Le circuit impose un autre kit aérodynamique, et la catégorie porte donc un autre nom | La grille est écrite pour toutes les variantes aérodynamiques connues ; si cela se reproduit, signalez le nom de la catégorie pour que la variante soit ajoutée |

La seconde explique pourquoi les circuits à faible appui comme Monza et Le Mans, et les ovales, tournaient autrefois avec un plateau générique : la voiture change de carrosserie, le jeu cherche la grille sous cet autre nom, ne trouve rien et retombe sur ses propres pilotes.

Le mod compare la grille réelle à ce qu'il a écrit, en piste, à chaque course. Il lui faut au moins quatre voitures évaluables — la vôtre et la voiture de sécurité ne comptent pas — et il ne se plaint que si moins de la moitié d'entre elles sont les nôtres : une grille courte ou un intrus isolé ne vous fera donc pas peur. Quand il se plaint, il écrit dans le journal de support laquelle des deux causes est en jeu, les noms des pilotes intrus et le remède. **Settings** → **Support** → **Activity log** contient le bouton **View log**, qui ouvre le dossier des journaux.

## Si quelque chose cloche

- **« Le même pilote apparaît deux fois sur la grille »** - dans une catégorie de carrière, chaque personne n'apparaît qu'une fois, et dans un week-end multiclasse, quelqu'un qui court déjà dans une catégorie plus rapide est écarté de la plus lente. Les classements comptent un pilote une seule fois par manche, sur son meilleur résultat, quel que soit le nombre de fois où une grille le liste. Une catégorie que la carrière ne fait jamais courir n'a pas de plateau de championnat derrière elle : sa grille répète une courte distribution sur les livrées disponibles et ajoute un numéro pour que les noms restent uniques, et c'est de là que vient un doublon suivi d'un chiffre.
- **« Les noms en course ne sont pas ceux que montre l'app »** - le jeu fait courir la grille qu'il a lue à son démarrage. Redémarrez Automobilista 2 depuis l'app. Si les noms en piste sont ceux des pilotes du jeu plutôt que les nôtres, la grille a été jetée : voir le tableau ci-dessus.
- **« Un rival apparaît sous forme de code au lieu d'un nom »** - c'est un pilote inventé par le monde pour occuper un baquet libéré par une retraite, il apparaît donc à partir de votre deuxième saison. La fabrication de son nom a échoué. Signalez-le avec la saison et la série.
- **« L'app annonçait une grille et c'est une autre qui est arrivée »** - vérifiez, dans cet ordre : si le jeu a été redémarré depuis votre dernière signature, si **Most cars on track** a changé depuis le dernier lancement, et si la catégorie fait partie de celles où le jeu a remplacé nos pilotes par les siens.
- **« L'agressivité est sur Low et ils me plongent quand même dessus »** - **Low** redistribue la dureté d'attaque du plateau ; il ne coupe pas l'attaque, et aucun rival n'est écrit passif. Les erreurs sont un curseur à part, et elles sont volontairement au maximum dans les catégories inférieures. Pour utiliser vos propres valeurs, mettez la ligne **AI difficulty** de **Settings** → **Race setup** → **Auto or Inherited** sur **Inherited**.
- **« Tous les rivaux attaquent de la même façon »** - **AI aggression** est sur **High** ou **Max**. Au-dessus de **Medium**, le jeu aplatit le caractère propre à chaque pilote.
- **« Restore originals refuse de se lancer »** - Automobilista 2 doit être complètement fermé, et le bouton demande deux fois. S'il annonce que le jeu tourne alors que vous pensez le contraire, fermez-le depuis Steam et réessayez.
- **« J'ai restauré mes fichiers et les grilles du mod sont revenues »** - appuyer sur **Play** les réécrit. C'est la restauration qui fonctionne comme prévu ; c'est la désinstallation qui les retire définitivement.
- **« Des voitures IA s'arrêtent en piste en panne d'essence »** - deux causes. Une interdiction de ravitailler lie aussi l'IA, et elle ne devrait exister que dans les séries où le vrai règlement interdisait le ravitaillement ; ailleurs, signalez la série. Sinon, vérifiez **Fuel Usage** dans les **Options** → **Gameplay** d'Automobilista 2 : un multiplicateur élevé resté d'une autre session vide tous les réservoirs, le vôtre compris.
- **« Tout le plateau rentre au stand au même tour »** - cela ne devrait pas arriver. La cible de carburant et le passage à la pluie sont propres à chaque pilote. Signalez la catégorie.

## Voir aussi

- [Difficulté et IA adaptative](FR-Difficulty-And-Adaptive-AI)
- [Le monde vivant](FR-The-Living-World)
- [**Paddock**](FR-Paddock)
- [Temps de course](FR-Times)
- [Les livrées et les packs de skins](FR-Skins-And-Liveries)
- [Les DLC et le contenu manquant](FR-DLC-And-Missing-Content)
- [Météo et format de course](FR-Weather-And-Race-Format)
- [**Settings**](FR-Settings)
- [Mise à jour et désinstallation](FR-Updating-And-Uninstalling)
- [Dépannage](FR-Troubleshooting)
- [Glossaire](FR-Glossary)

---

[English](Rivals-And-Grids) · [Español](ES-Rivals-And-Grids) · [Português](PT-Rivals-And-Grids) · [Italiano](IT-Rivals-And-Grids) · [Deutsch](DE-Rivals-And-Grids) · **Français** · [Русский](RU-Rivals-And-Grids) · [한국어](KO-Rivals-And-Grids)

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
