# Difficulté et IA adaptative

Le niveau d'IA avec lequel part chaque course : d'où sort le chiffre, ce qui le fait bouger tout seul, et comment le reprendre en main.

## Un seul chiffre, entre 70 et 120

Tout ce qui suit tourne autour d'une seule valeur : la force de l'IA que le mod inscrit dans votre course. Elle va de 70 à 120 — la règle graduée du curseur d'étalonnage, celle sur laquelle est tracée chaque ligne de **Difficulté par catégorie** (la difficulté catégorie par catégorie) — et le mod n'écrit jamais rien en dehors.

C'est dans **Réglages** → **Difficulté** que vous décidez comment ce chiffre est choisi. Le sous-titre du bloc annonce *Sets the overall challenge*, et il contient six cartes : **Facile**, **Moyenne**, **Difficile**, **Extreme**, **Adaptive** et **Fixed**.

Vous pouvez toujours vérifier avec quel chiffre une course est réellement partie, sans rien croire de cette page. Pendant que le mod prépare votre course, le panneau qu'il dessine par-dessus le jeu affiche **AI DIFFICULTY** suivi de la valeur, puis l'agressivité sous la forme `agr`. Et **Réglages** → **Support** → **Journal d'activité** → **Voir le journal** ouvre le dossier où vivent vos journaux. Chaque changement de difficulté y est consigné, avec la catégorie, le chiffre d'avant et le chiffre d'après.

## Les six modes

| Carte | Ce qui fixe le chiffre | Où il atterrit |
|---|---|---|
| **Facile** | Le niveau de la série où vous entrez | 70 à 80 |
| **Moyenne** | Le niveau de la série où vous entrez | 80 à 90 |
| **Difficile** | Le niveau de la série où vous entrez | 90 à 100 |
| **Extreme** | Le niveau de la série où vous entrez | 100 à 120 |
| **Adaptive** | Votre propre rythme, retenu catégorie par catégorie | 70 à 120 |
| **Fixed** | Vous | 70 à 120 |

Les quatre préréglages sont une rampe à l'intérieur de leur bande. Une série de niveau 1 prend le bas de la bande, une série de niveau 7 le haut, et les niveaux intermédiaires se répartissent régulièrement. Le niveau en question est celui de la série, pas le vôtre : c'est le **TIER N** affiché sur une série dans **Paddock** (le paddock, où l'on voit les baquets et qui les occupe), et les niveaux **L1** à **L7** d'**Arbre** (l'arbre des catégories). L'année du calendrier n'entre pas en ligne de compte : un préréglage ne devient pas plus dur parce qu'une saison s'est achevée. Il devient plus dur quand vous montez dans l'échelle.

Cela explique aussi le plancher sur lequel butent certains. **Moyenne** démarre à 80 et ne descend jamais en dessous, parce que 80 est le bas de sa bande. **Facile** est le préréglage qui tourne sous 80. **Adaptive** et **Fixed** peuvent tous les deux descendre à 70.

**Fixed** est celui qui ignore tout le reste. Sélectionnez-le et la carte fait apparaître un curseur, réglé sur 90 au départ ; la valeur que vous y laissez est celle de toutes vos courses, la même dans une monotype de débutants que dans un prototype d'usine, quels que soient vos résultats.

Un point sur lequel les cartes en promettent trop. Les descriptions des préréglages parlent d'aides, de dégâts et de pénalités — *Gentle AI, all assists, no damage*, *Max AI, no assists, full damage and strict penalties*. Le mode n'écrit que le chiffre de l'IA. Les aides, les dégâts et les pénalités restent exactement là où vous les avez réglés dans les options d'AMS2, quel que soit le mode.

## La difficulté adaptative

**Adaptive** est le mode sur lequel reste un nouveau profil après la course d'étalonnage, et c'est le seul qui apprenne.

### Ce n'est pas un chiffre, c'en est un par catégorie

Le grand nombre de la carte **Adaptive**, c'est votre niveau : la moyenne des catégories que vous avez réellement courues, une catégorie une voix, plus votre **Manual trim** (le décalage manuel). La carte le dit elle-même : *Your level: the average across your categories.*

Le chiffre auquel tourne une course, lui, est celui de la catégorie concernée, plus ce même décalage. Les deux valeurs ne coïncident donc presque jamais, et c'est la raison habituelle pour laquelle l'app et le jeu semblent se contredire.

Survolez le grand nombre : **PAR CATÉGORIE** se déplie, une ligne par catégorie, avec son chiffre, son écart à votre niveau et le nombre de courses sur lesquelles il repose. **Voir plus** ouvre **Difficulté par catégorie**, le panneau complet, où chaque catégorie est tracée sur la même règle de 70 à 120 avec un repère sur votre niveau : on voit d'un coup d'œil celles qui sont hautes et celles qui sont basses.

Une catégorie que vous n'avez jamais courue n'a pas de chiffre à elle. Elle emprunte le vôtre. Dans le survol **PAR CATÉGORIE**, sa ligne indique *de la communauté · pas encore couru* à la place du compteur de courses ; dans **Difficulté par catégorie**, elle porte la mention **AMORCÉE** et son chiffre est précédé d'un `≈`. Courez-la une fois et elle commence à tenir le sien.

Une catégorie que vous courez pour la première fois part de votre nombre habituel, plus l'essentiel de ce qu'il a fallu à d'autres joueurs lors de leurs premières courses dans celle-ci, mesuré à partir de données de course partagées. TSI Cup et le karting partent 8 points plus haut, Copa Uno 1 plus haut, et les voitures TC60S 3 ou 4 plus bas. Votre première saison vise à vous faire rouler deuxième ou troisième, assez près pour gagner quelques courses, et lors de vos trois premières courses dans chaque catégorie, il s'ajuste plus vite, jusqu'à 16 points par course dans un sens ou dans l'autre. À partir de la quatrième course, et à partir de votre deuxième saison, il bouge d'au plus 8 points par course, et une course inhabituelle ne change le nombre que si vous acceptez la proposition.

### Ce qu'une course lui apprend

Le temps au tour, et rien d'autre. La référence, ce sont les IA qui se battent pour le podium dans votre propre catégorie, et le signal, c'est l'écart entre votre meilleur tour et le leur. Votre place à l'arrivée, vos points et vos gains n'entrent pas en ligne de compte.

Une course n'apprend rien du tout dès que l'une de ces conditions est remplie :

- Vous n'avez pas terminé. Un abandon ne dit rien du rythme.
- Vous n'avez signé aucun tour valable.
- Moins de trois rivaux de votre propre catégorie ont signé un tour. Dans une course multiclasse, seule la vôtre compte.
- C'était un essai chez une équipe — un **Tryout** —, un **TEST DE SUPERLICENCE** (l'épreuve qui délivre la superlicence) ou la course d'étalonnage.

- **Difficulté de l'IA** était sur **Hérité** dans **Réglages** → **Réglages de course** : le mod ignore alors à quel niveau la course a tourné.
- Vous n'êtes pas sur **Adaptive**. Les préréglages et **Fixed** figent chaque catégorie là où elle se trouve.

Une course sous la pluie fait bouger le nombre comme une course sur sec, et le nombre descend aussi vite qu'il monte.

Le journal note laquelle de ces conditions s'est appliquée. Une catégorie verrouillée ne figure pas dans cette liste : la course compte quand même et votre tour est bien mesuré, c'est seulement le chiffre qui ne bouge pas.

Une course seule ne fait pas non plus basculer une catégorie. Chacune tranche sur ses courses récentes plutôt que sur le dernier résultat, si bien qu'un mauvais après-midi sur un circuit que vous ne connaissez pas se retrouve minoritaire. L'exception, c'est une course nettement perdue : quand vous avez été battu de loin, la correction passe directement au lieu d'attendre deux week-ends de confirmation.

### Le décalage manuel

L'**ajustement manuel** se trouve dans la carte **Adaptative** une fois la carte sélectionnée : des boutons moins et plus autour d'un nombre signé, de -10 à +10. Il s'applique par-dessus toutes les catégories, et c'est un décalage volontaire plutôt qu'une correction — le mod sait que vous l'avez demandé et ne cherche pas à le désapprendre.

Servez-vous-en quand le mode a le bon chiffre et que vous voulez courir au-dessus ou en dessous malgré tout.

### Les verrous

**Voir plus** → **Difficulté par catégorie** place un cadenas sur chaque ligne et un interrupteur **Tout verrouiller** en haut.

Une catégorie verrouillée cesse de bouger. Ses courses comptent toujours pour tout le reste — argent, XP, championnat, classement — et le cadenas ne fige pas votre **Manual trim**, qui continue de s'appliquer par-dessus. Le panneau le dit en bas : *Le verrou gèle ce que le mode apprend. Tes courses comptent toujours, l'ajustement manuel s'applique toujours, et la catégorie compte toujours pour ton niveau.*

Une catégorie **AMORCÉE** ne peut pas être verrouillée seule, et son cadenas est grisé avec la raison : elle n'a pas de chiffre à figer, puisqu'elle suit encore votre niveau. **Tout verrouiller** la couvre en revanche, et avec **Tout verrouiller** activé, une catégorie que vous abordez pour la première fois part de votre niveau et y reste.

## Après la course

**Résultats** (l'écran de fin de course) contient deux cartes sur la difficulté, et elles ne font pas la même chose.

**Comment c'était** pose la question *Comment était le rythme de l'IA ?* sur une échelle en cinq crans, de **Beaucoup trop facile** à **Beaucoup trop difficile**, avec des motifs facultatifs en dessous : *Ils roulaient en peloton serré*, *Ils étaient éparpillés, aucune bagarre*, *Ils conduisaient comme des robots*, *Tout le monde s'est arrêté au même tour*, *Ils ne défendent ni ne dépassent*, *Le départ et le premier tour*, *Leur rythme sous la pluie*, *C'était ma voiture, ou moi, pas eux*. Cocher un cran suffit : le bouton **Send** ne fait que confirmer un enregistrement déjà effectué.

Son effet sur votre partie est volontairement modeste. Seuls les deux extrêmes comptent, uniquement si vous donnez le même deux fois de suite dans la même catégorie, et la catégorie bouge alors d'un seul point. Tout ce qui est entre les deux ne change rien chez vous, et une catégorie que vous n'avez pas encore courue n'a pas de chiffre à pousser : la réponse ne fait alors que partir. Sur un préréglage ou sur **Fixed**, elle ne bouge rien du tout, et la carte vous dit où elle va : *Your answer goes out with this race when you leave this screen*, ou *Sharing is off, so this stays on your machine and only tunes your own game*.

**Écart inhabituel** est la carte objective, et elle n'apparaît que lorsque l'écart était trop large pour être pris au sérieux. Elle affiche *You lapped X% faster than the AI fighting for the podium. Too big a gap to take at face value: it can be the track or the class, not your level*, et propose le niveau qu'elle retiendrait si elle croyait la course : **Set it to 96** contre **C'était ponctuel**. Cela fonctionne aussi dans l'autre sens : quand c'est l'IA qui allait plus vite, la carte s'ouvre sur *The AI fighting for the podium lapped X% faster than you*.

Lisez la ligne du dessous avant de quitter l'écran. Quand elle dit *If you do not answer, this race will not count toward the adaptive difficulty*, c'est que le mod n'a rien appliqué et qu'il vous attend : refuser, ignorer ou fermer le jeu laissent la catégorie exactement où elle était. C'est délibéré : un écart aberrant vient d'ordinaire d'une voiture cassée ou d'un pneu ruiné plutôt que d'une mauvaise difficulté, et une sortie de route ne doit pas vous coûter plusieurs week-ends propres de remontée.

La proposition n'est jamais armée pour une catégorie verrouillée.

## Agressivité et erreurs

Ce sont des réglages distincts, et aucun des deux n'est le chiffre de difficulté.

**Agressivité de l'IA**, sous **Difficulté** dans **Réglages**, propose cinq boutons : **Auto**, **Basse**, **Moyenne**, **Haute** et **Max**. **Auto** se pose sur **Moyenne** à tous les échelons de l'échelle, et ce n'est pas un oubli.

La raison mérite d'être connue avant d'aller chercher **Haute**. Chaque rival de votre grille porte sa propre agressivité, issue de sa fiche de pilote : certains défendent bec et ongles, d'autres s'écartent. Le curseur global d'agressivité d'AMS2 ne s'ajoute pas à ces valeurs, il les écrase. À **Max**, tous les pilotes de la grille sont épinglés à l'agressivité maximale ; à **Haute**, ils sont tassés dans une bande étroite près du haut ; ce n'est qu'à **Moyenne** et en dessous que chaque rival conserve le caractère qu'on lui a donné. Montez le curseur et vous obtenez un peloton d'attaquants identiques.

**Basse** ne coupe donc pas le contact. Il abaisse la manière dont le peloton attaque et défend dans son ensemble ; le rival écrit comme agressif reste la voiture la plus agressive en piste. Et une course ignore complètement le réglage : un **TEST DE SUPERLICENCE** tourne toujours à l'agressivité maximale, à 120 d'IA, avec les erreurs d'IA du jeu désactivées, parce qu'il est fait pour être difficile à gagner.

Les erreurs ne sont pas à vous tant que **Difficulté de l'IA** est sur **Auto**. Le mod écrit le réglage d'erreurs de l'IA propre à AMS2 pour chaque course : le maximum dans les séries jusqu'au niveau 4, un cran en dessous à partir du niveau 5. Les événements spéciaux font exception : chacun fixe le sien, et celui qui ne le précise pas utilise le réglage **x2** du jeu. Les rivaux bloquent les roues, élargissent et jettent des places plus souvent dans les catégories juniors que dans l'élite, ce qui fait partie de ce qui donne au bas de l'échelle l'air du bas de l'échelle. Si vous préférez garder votre propre valeur, mettez **Difficulté de l'IA** sur **Hérité** dans **Réglages** → **Réglages de course** — mais cela vous remet tout le bloc, difficulté comprise, et la catégorie n'apprend alors plus rien.

Il y a un seul nombre par catégorie, pluie comprise. Sous la pluie, vous courez avec le nombre de votre catégorie, et la différence entre pilotes vient de l'aptitude au mouillé de chacun ; par forte pluie, TSI Cup et le karting tiennent compte de la façon très différente dont l'IA y roule.

## Ce que vaut la difficulté

Le niveau auquel vous courez ne rapporte pas des points gratuits. Chaque rival compte davantage au classement quand l'IA est réglée haut, si bien que la même victoire paie une plus grosse montée, et la réputation que rapporte une arrivée dans les points suit elle aussi le niveau d'IA. Les primes et l'XP, eux, ne bougent pas avec : ils dépendent de la série, du plateau et de votre place à l'arrivée.

Ce Rating est le nombre du coin supérieur droit de l'app, sous votre nom, étiqueté **COTE**. Les points de réputation sont un chiffre à part, sur l'encadré **REP** de **Résultats**.

## Les courses qui n'utilisent jamais votre chiffre

| Course | Le niveau auquel tourne l'IA |
|---|---|
| La course d'étalonnage | Celui que vous avez laissé sur le curseur, sur l'écran du manager |
| Un tryout | Le nombre qu'aurait une course de cette série, selon votre mode de difficulté et le niveau propre à la catégorie |
| **TEST DE SUPERLICENCE** | 120, agressivité maximale, erreurs d'IA désactivées |
| Toute course avec **Difficulté de l'IA** sur **Hérité** | Ce que votre propre Custom Race avait en dernier |

Aucun des quatre n'apprend quoi que ce soit à vos catégories. En difficulté adaptative, les tryouts sont un peu plus durs depuis la 0.8.3 : battre quatre rivaux demande à peu près le rythme d'une bagarre en tête d'un plateau complet. En difficulté fixe, votre nombre est respecté.

## Si quelque chose cloche

- **« La première saison est bien trop facile, même avec l'IA à 120 »** - vérifiez avec quel chiffre la course est réellement partie, sur le panneau de préparation que le mod dessine par-dessus le jeu : il affiche **AI DIFFICULTY**. Si vous avez saisi 120 dans les menus d'AMS2, le mod l'a écrasé au lancement, et c'est précisément son rôle. Sur un préréglage, la valeur vient du niveau de la série : une série de niveau 1 prend le bas de la bande, soit 100 sur **Extreme**, pas 120. **Fixed** est le mode qui tourne exactement à ce que vous saisissez, partout.
- **« Est-ce que ça monte après la première saison ? »** - non. Le changement d'année n'y touche pas. Un préréglage monte à mesure que vous courez des séries de niveau plus élevé, et **Adaptive** monte quand vous tournez plus vite que la référence du podium dans une catégorie.
- **« Les rivaux de mon fichier Custom AI Drivers sont à 0,3 — c'est ça, la difficulté ? »** - non. Le chiffre de chaque rival y est sa part du niveau d'IA, pas un niveau à lui : le haut du plateau se tient près du sommet de la fourchette et la queue en dessous, et c'est cet étalement qui fait qu'une grille de débutants s'étire et qu'une grille de professionnels arrive pare-chocs contre pare-chocs. Monter le niveau d'IA remonte tout le plateau ; cela ne change pas ces chiffres.
- **« Le chiffre adaptatif de l'app n'est pas celui que j'ai vu dans le jeu »** - le grand nombre de la carte, c'est votre niveau, la moyenne de vos catégories, plus le décalage. La course, elle, tourne au chiffre propre à la catégorie, plus ce même décalage. Survolez-le, lisez **PAR CATÉGORIE** et comparez la ligne de la catégorie que vous venez de courir.
- **« Pourquoi ça ne descend pas sous 80 ? »** - si vous êtes sur **Moyenne**, 80 est le bas de sa bande, par construction ; **Facile** est le préréglage qui tourne entre 70 et 80. Sur **Adaptive**, on peut descendre à 70, mais le grand nombre est une moyenne : une seule catégorie qui baisse ne le bouge presque pas, lisez plutôt les lignes. Et vérifiez qu'il apprend, tout simplement : une catégorie n'apprend rien d'une course que vous avez abandonnée, d'une course où moins de trois rivaux de votre catégorie ont signé un tour, tant qu'elle est verrouillée, ou tant que **Difficulté de l'IA** est sur **Hérité**.
- **« J'ai choisi Facile à la création du profil et l'IA n'est pas différente »** - c'était le **Rythme de carrière**, pas la difficulté. Il met à l'échelle l'argent, la REP et l'XP gagnés d'un quart dans un sens ou dans l'autre, et ne change pas l'IA en piste. Vous pouvez le modifier dans **Réglages** ; l'IA se règle dans le bloc **Difficulté**.
- **« L'agressivité est sur Low et ils me plongent quand même dessus »** - **Basse** abaisse l'ensemble du plateau, il ne désarme pas les rivaux agressifs, qui gardent leur caractère. Vérifiez aussi que la course n'était pas un **TEST DE SUPERLICENCE**, qui tourne toujours à l'agressivité maximale quel que soit votre réglage.
- **« J'ai réglé les erreurs d'IA au minimum dans le jeu et elles reviennent modifiées »** - le mod écrit ce réglage à chaque course tant que **Difficulté de l'IA** est sur **Auto** : le maximum jusqu'au niveau 4, un cran en dessous au-delà. **Hérité** vous le rend, avec la difficulté.
- **« Une catégorie affiche un chiffre que je n'ai jamais atteint en course »** - cherchez **AMORCÉE** et *de la communauté · pas encore couru* sur la ligne. Elle suit votre niveau, plus une correction si cette catégorie en a une. Votre première course y remplace les deux.
- **« La difficulté de la catégorie n'a pas bougé après une course »** - ouvrez **Réglages** → **Support** → **Voir le journal** et lisez les fichiers du dossier qui s'ouvre. Une course ignorée y consigne pourquoi, et une course qui a bien appris quelque chose y consigne le chiffre d'avant et le chiffre d'après.
- **« J'ai répondu Way too easy et rien ne s'est passé »** - il faut la même réponse extrême deux fois de suite dans la même catégorie. Elle ne fait rien en dehors d'**Adaptive**, rien dans une catégorie que vous n'avez pas encore courue, et rien dans une catégorie verrouillée.
- **« J'ai eu la carte Unusual gap, je l'ai ignorée, et la difficulté n'a pas bougé »** - c'est le résultat prévu. Quand la carte prévient que la course ne comptera pas sans réponse, c'est que rien n'a été appliqué, et le seul bouton qui change quelque chose est **Set it to**.
- **« J'ai verrouillé une catégorie et mon niveau a quand même changé »** - le verrou fige le chiffre propre à cette catégorie. Elle continue de compter dans la moyenne, votre décalage s'applique toujours par-dessus, et les autres catégories continuent d'apprendre.

## Voir aussi

- [Réglages](FR-Settings)
- [La course de calibration](FR-The-Calibration-Race)
- [Rivaux et grilles](FR-Rivals-And-Grids)
- [Lire vos résultats](FR-Reading-Your-Results)
- [Superlicences](FR-Superlicenses)
- [La course d'essai](FR-Tryouts)
- [Créer votre pilote](FR-Creating-Your-Driver)
- [Météo et format de course](FR-Weather-And-Race-Format)
- [Glossaire](FR-Glossary)
- [Dépannage](FR-Troubleshooting)

---

[English](Difficulty-And-Adaptive-AI) · [Español](ES-Difficulty-And-Adaptive-AI) · [Português](PT-Difficulty-And-Adaptive-AI) · [Italiano](IT-Difficulty-And-Adaptive-AI) · [Deutsch](DE-Difficulty-And-Adaptive-AI) · **Français** · [Русский](RU-Difficulty-And-Adaptive-AI) · [한국어](KO-Difficulty-And-Adaptive-AI)

_Zero to Apex 0.8.3 - page reviewed 2026-12-22._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
