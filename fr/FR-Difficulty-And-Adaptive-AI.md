# Difficulté et IA adaptative

Le niveau d'IA avec lequel part chaque course : d'où sort le chiffre, ce qui le fait bouger tout seul, et comment le reprendre en main.

## Un seul chiffre, entre 70 et 120

Tout ce qui suit tourne autour d'une seule valeur : la force de l'IA que le mod inscrit dans votre course. Elle va de 70 à 120 — la règle graduée du curseur d'étalonnage, celle sur laquelle est tracée chaque ligne de **Difficulty by category** (la difficulté catégorie par catégorie) — et le mod n'écrit jamais rien en dehors.

C'est dans **Settings** (les réglages) → **Difficulty** que vous décidez comment ce chiffre est choisi. Le sous-titre du bloc annonce *Sets the overall challenge*, et il contient six cartes : **Easy**, **Medium**, **Hard**, **Extreme**, **Adaptive** et **Fixed**.

Vous pouvez toujours vérifier avec quel chiffre une course est réellement partie, sans rien croire de cette page. Pendant que le mod prépare votre course, le panneau qu'il dessine par-dessus le jeu affiche **AI DIFFICULTY** suivi de la valeur, puis l'agressivité sous la forme `agr`. Et **Settings** → **Support** → **Activity log** → **View log** ouvre le dossier où vivent vos journaux. Chaque changement de difficulté y est consigné, avec la catégorie, le chiffre d'avant et le chiffre d'après.

## Les six modes

| Carte | Ce qui fixe le chiffre | Où il atterrit |
|---|---|---|
| **Easy** | Le niveau de la série où vous entrez | 70 à 80 |
| **Medium** | Le niveau de la série où vous entrez | 80 à 90 |
| **Hard** | Le niveau de la série où vous entrez | 90 à 100 |
| **Extreme** | Le niveau de la série où vous entrez | 100 à 120 |
| **Adaptive** | Votre propre rythme, retenu catégorie par catégorie | 70 à 120 |
| **Fixed** | Vous | 70 à 120 |

Les quatre préréglages sont une rampe à l'intérieur de leur bande. Une série de niveau 1 prend le bas de la bande, une série de niveau 7 le haut, et les niveaux intermédiaires se répartissent régulièrement. Le niveau en question est celui de la série, pas le vôtre : c'est le **TIER N** affiché sur une série dans **Paddock** (le paddock, où l'on voit les baquets et qui les occupe), et les niveaux **L1** à **L7** de **Tree** (l'arbre des catégories). L'année du calendrier n'entre pas en ligne de compte : un préréglage ne devient pas plus dur parce qu'une saison s'est achevée. Il devient plus dur quand vous montez dans l'échelle.

Cela explique aussi le plancher sur lequel butent certains. **Medium** démarre à 80 et ne descend jamais en dessous, parce que 80 est le bas de sa bande. **Easy** est le préréglage qui tourne sous 80. **Adaptive** et **Fixed** peuvent tous les deux descendre à 70.

**Fixed** est celui qui ignore tout le reste. Sélectionnez-le et la carte fait apparaître un curseur, réglé sur 90 au départ ; la valeur que vous y laissez est celle de toutes vos courses, la même dans une monotype de débutants que dans un prototype d'usine, quels que soient vos résultats.

Un point sur lequel les cartes en promettent trop. Les descriptions des préréglages parlent d'aides, de dégâts et de pénalités — *Gentle AI, all assists, no damage*, *Max AI, no assists, full damage and strict penalties*. Le mode n'écrit que le chiffre de l'IA. Les aides, les dégâts et les pénalités restent exactement là où vous les avez réglés dans les options d'AMS2, quel que soit le mode.

## La difficulté adaptative

**Adaptive** est le mode sur lequel reste un nouveau profil après la course d'étalonnage, et c'est le seul qui apprenne.

### Ce n'est pas un chiffre, c'en est un par catégorie

Le grand nombre de la carte **Adaptive**, c'est votre niveau : la moyenne des catégories que vous avez réellement courues, une catégorie une voix, plus votre **Manual trim** (le décalage manuel). La carte le dit elle-même : *Your level: the average across your categories.*

Le chiffre auquel tourne une course, lui, est celui de la catégorie concernée, plus ce même décalage. Les deux valeurs ne coïncident donc presque jamais, et c'est la raison habituelle pour laquelle l'app et le jeu semblent se contredire.

Survolez le grand nombre : **BY CATEGORY** se déplie, une ligne par catégorie, avec son chiffre, son écart à votre niveau et le nombre de courses sur lesquelles il repose. **See more** ouvre **Difficulty by category**, le panneau complet, où chaque catégorie est tracée sur la même règle de 70 à 120 avec un repère sur votre niveau : on voit d'un coup d'œil celles qui sont hautes et celles qui sont basses.

Une catégorie que vous n'avez jamais courue n'a pas de chiffre à elle. Elle emprunte le vôtre. Dans le survol **BY CATEGORY**, sa ligne indique *from the community · not raced yet* à la place du compteur de courses ; dans **Difficulty by category**, elle porte la mention **SEEDED** et son chiffre est précédé d'un `≈`. Courez-la une fois et elle commence à tenir le sien.

Quelques catégories démarrent volontairement décalées, parce que l'IA du jeu y est connue pour être trop tendre ou trop dure et qu'assez de courses partagées l'ont montré. Il n'y en a qu'une aujourd'hui : la TSI Cup commence deux points plus haut que votre niveau, ce que vous voyez sous la forme d'un `+2` sur sa ligne **SEEDED** avant même d'y avoir mis les roues. Dès votre première course dans la catégorie, votre propre résultat prend le relais et la correction cesse de s'appliquer.

### Ce qu'une course lui apprend

Le temps au tour, et rien d'autre. La référence, ce sont les IA qui se battent pour le podium dans votre propre catégorie, et le signal, c'est l'écart entre votre meilleur tour et le leur. Votre place à l'arrivée, vos points et vos gains n'entrent pas en ligne de compte.

Une course n'apprend rien du tout dès que l'une de ces conditions est remplie :

- Vous n'avez pas terminé. Un abandon ne dit rien du rythme.
- Vous n'avez signé aucun tour valable.
- Moins de trois rivaux de votre propre catégorie ont signé un tour. Dans une course multiclasse, seule la vôtre compte.
- C'était un essai chez une équipe — un **Tryout** —, un **Superlicense Test** (l'épreuve qui délivre la superlicence) ou la course d'étalonnage.
- **AI difficulty** était sur **Inherited** dans **Settings** → **Race setup** : le mod ignore alors à quel niveau la course a tourné.
- Vous n'êtes pas sur **Adaptive**. Les préréglages et **Fixed** figent chaque catégorie là où elle se trouve.

Le journal note laquelle de ces conditions s'est appliquée. Une catégorie verrouillée ne figure pas dans cette liste : la course compte quand même et votre tour est bien mesuré, c'est seulement le chiffre qui ne bouge pas.

Une course seule ne fait pas non plus basculer une catégorie. Chacune tranche sur ses courses récentes plutôt que sur le dernier résultat, si bien qu'un mauvais après-midi sur un circuit que vous ne connaissez pas se retrouve minoritaire. L'exception, c'est une course nettement perdue : quand vous avez été battu de loin, la correction passe directement au lieu d'attendre deux week-ends de confirmation.

### Le décalage manuel

**Manual trim** apparaît dans la carte **Adaptive** une fois celle-ci sélectionnée : un bouton moins et un bouton plus autour d'un nombre signé, de -5 à +5. Il s'applique par-dessus toutes les catégories, et c'est un décalage voulu, pas une correction : le mod sait que vous l'avez demandé et ne cherche pas à le réapprendre à l'envers.

Servez-vous-en quand le mode a le bon chiffre et que vous voulez courir au-dessus ou en dessous malgré tout.

### Les verrous

**See more** → **Difficulty by category** place un cadenas sur chaque ligne et un interrupteur **Lock all** en haut.

Une catégorie verrouillée cesse de bouger. Ses courses comptent toujours pour tout le reste — argent, XP, championnat, classement — et le cadenas ne fige pas votre **Manual trim**, qui continue de s'appliquer par-dessus. Le panneau le dit en bas : *The lock freezes what the mode learns. Your races still count, the manual trim still applies, and the category still counts toward your level.*

Une catégorie **SEEDED** ne peut pas être verrouillée seule, et son cadenas est grisé avec la raison : elle n'a pas de chiffre à figer, puisqu'elle suit encore votre niveau. **Lock all** la couvre en revanche, et avec **Lock all** activé, une catégorie que vous abordez pour la première fois part de votre niveau et y reste.

## Après la course

**Results** (l'écran de fin de course) contient deux cartes sur la difficulté, et elles ne font pas la même chose.

**How did it feel** pose la question *How was the AI pace in this race?* sur une échelle en cinq crans, de **Way too easy** à **Way too hard**, avec des motifs facultatifs en dessous : *They ran in a tight pack*, *They were spread out, no fight*, *They drove like robots*, *Everyone pitted on the same lap*, *They never defend or overtake*, *The start and first lap*, *Their pace in the wet*, *It was my car or my day, not them*. Cocher un cran suffit : le bouton **Send** ne fait que confirmer un enregistrement déjà effectué.

Son effet sur votre partie est volontairement modeste. Seuls les deux extrêmes comptent, uniquement si vous donnez le même deux fois de suite dans la même catégorie, et la catégorie bouge alors d'un seul point. Tout ce qui est entre les deux ne change rien chez vous, et une catégorie que vous n'avez pas encore courue n'a pas de chiffre à pousser : la réponse ne fait alors que partir. Sur un préréglage ou sur **Fixed**, elle ne bouge rien du tout, et la carte vous dit où elle va : *Your answer goes out with this race when you leave this screen*, ou *Sharing is off, so this stays on your machine and only tunes your own game*.

**Unusual gap** est la carte objective, et elle n'apparaît que lorsque l'écart était trop large pour être pris au sérieux. Elle affiche *You lapped X% faster than the AI fighting for the podium. Too big a gap to take at face value: it can be the track or the class, not your level*, et propose le niveau qu'elle retiendrait si elle croyait la course : **Set it to 96** contre **It was a one off**. Cela fonctionne aussi dans l'autre sens : quand c'est l'IA qui allait plus vite, la carte s'ouvre sur *The AI fighting for the podium lapped X% faster than you*.

Lisez la ligne du dessous avant de quitter l'écran. Quand elle dit *If you do not answer, this race will not count toward the adaptive difficulty*, c'est que le mod n'a rien appliqué et qu'il vous attend : refuser, ignorer ou fermer le jeu laissent la catégorie exactement où elle était. C'est délibéré : un écart aberrant vient d'ordinaire d'une voiture cassée ou d'un pneu ruiné plutôt que d'une mauvaise difficulté, et une sortie de route ne doit pas vous coûter plusieurs week-ends propres de remontée.

La proposition n'est jamais armée pour une catégorie verrouillée.

## Agressivité et erreurs

Ce sont des réglages distincts, et aucun des deux n'est le chiffre de difficulté.

**AI aggression**, sous **Difficulty** dans **Settings**, propose cinq boutons : **Auto**, **Low**, **Medium**, **High** et **Max**. **Auto** se pose sur **Medium** à tous les échelons de l'échelle, et ce n'est pas un oubli.

La raison mérite d'être connue avant d'aller chercher **High**. Chaque rival de votre grille porte sa propre agressivité, issue de sa fiche de pilote : certains défendent bec et ongles, d'autres s'écartent. Le curseur global d'agressivité d'AMS2 ne s'ajoute pas à ces valeurs, il les écrase. À **Max**, tous les pilotes de la grille sont épinglés à l'agressivité maximale ; à **High**, ils sont tassés dans une bande étroite près du haut ; ce n'est qu'à **Medium** et en dessous que chaque rival conserve le caractère qu'on lui a donné. Montez le curseur et vous obtenez un peloton d'attaquants identiques.

**Low** ne coupe donc pas le contact. Il abaisse la manière dont le peloton attaque et défend dans son ensemble ; le rival écrit comme agressif reste la voiture la plus agressive en piste. Et une course ignore complètement le réglage : un **Superlicense Test** tourne toujours à l'agressivité maximale, à 120 d'IA, avec les erreurs d'IA du jeu désactivées, parce qu'il est fait pour être difficile à gagner.

Les erreurs ne sont pas les vôtres à régler tant qu'**AI difficulty** est sur **Auto**. Le mod écrit le réglage d'erreurs d'IA d'AMS2 pour chaque course : le maximum dans les séries jusqu'au niveau 4, un cran en dessous à partir du niveau 5. Les rivaux bloquent leurs roues, partent au large et jettent des places bien plus souvent dans les catégories juniors que dans l'élite, et c'est en partie ce qui donne au bas de l'échelle son goût de bas de l'échelle. Si vous préférez conserver votre propre valeur, mettez **AI difficulty** sur **Inherited** dans **Settings** → **Race setup** — mais cela rend tout le bloc, difficulté comprise, et la catégorie n'apprend alors plus rien.

La pluie est traitée à part. Si une séance du week-end est mouillée, le réglage de l'IA sur le mouillé baisse, et d'autant plus qu'il pleut fort. Le chiffre du sec n'est pas touché.

## Ce que vaut la difficulté

Le niveau auquel vous courez ne rapporte pas des points gratuits. Chaque rival compte davantage au classement quand l'IA est réglée haut, si bien que la même victoire paie une plus grosse montée, et la réputation que rapporte une arrivée dans les points suit elle aussi le niveau d'IA. Les primes et l'XP, eux, ne bougent pas avec : ils dépendent de la série, du plateau et de votre place à l'arrivée.

Ce classement, c'est le nombre en haut à droite de l'app, sous votre nom, celui qui porte l'étiquette **REP** et compte quatre chiffres. Cette étiquette est mal placée. **Ce nombre est votre Rating, pas vos points de réputation** — les points de réputation sont le petit chiffre de **Market** (le marché), sous **REPUTATION**. L'étiquette sera corrigée ; en attendant, lisez ce coin comme votre Rating.

## Les courses qui n'utilisent jamais votre chiffre

| Course | Le niveau auquel tourne l'IA |
|---|---|
| La course d'étalonnage | Celui que vous avez laissé sur le curseur, sur l'écran du manager |
| Un essai (**Tryout**) | Fixé à 80, le même pour tout le monde |
| **Superlicense Test** | 120, agressivité maximale, erreurs d'IA désactivées |
| Toute course avec **AI difficulty** sur **Inherited** | Ce que votre propre Custom Race avait en dernier |

Aucune des quatre n'apprend quoi que ce soit à vos catégories.

## Si quelque chose cloche

- **« La première saison est bien trop facile, même avec l'IA à 120 »** - vérifiez avec quel chiffre la course est réellement partie, sur le panneau de préparation que le mod dessine par-dessus le jeu : il affiche **AI DIFFICULTY**. Si vous avez saisi 120 dans les menus d'AMS2, le mod l'a écrasé au lancement, et c'est précisément son rôle. Sur un préréglage, la valeur vient du niveau de la série : une série de niveau 1 prend le bas de la bande, soit 100 sur **Extreme**, pas 120. **Fixed** est le mode qui tourne exactement à ce que vous saisissez, partout.
- **« Est-ce que ça monte après la première saison ? »** - non. Le changement d'année n'y touche pas. Un préréglage monte à mesure que vous courez des séries de niveau plus élevé, et **Adaptive** monte quand vous tournez plus vite que la référence du podium dans une catégorie.
- **« Les rivaux de mon fichier Custom AI Drivers sont à 0,3 — c'est ça, la difficulté ? »** - non. Le chiffre de chaque rival y est sa part du niveau d'IA, pas un niveau à lui : le haut du plateau se tient près du sommet de la fourchette et la queue en dessous, et c'est cet étalement qui fait qu'une grille de débutants s'étire et qu'une grille de professionnels arrive pare-chocs contre pare-chocs. Monter le niveau d'IA remonte tout le plateau ; cela ne change pas ces chiffres.
- **« Le chiffre adaptatif de l'app n'est pas celui que j'ai vu dans le jeu »** - le grand nombre de la carte, c'est votre niveau, la moyenne de vos catégories, plus le décalage. La course, elle, tourne au chiffre propre à la catégorie, plus ce même décalage. Survolez-le, lisez **BY CATEGORY** et comparez la ligne de la catégorie que vous venez de courir.
- **« Pourquoi ça ne descend pas sous 80 ? »** - si vous êtes sur **Medium**, 80 est le bas de sa bande, par construction ; **Easy** est le préréglage qui tourne entre 70 et 80. Sur **Adaptive**, on peut descendre à 70, mais le grand nombre est une moyenne : une seule catégorie qui baisse ne le bouge presque pas, lisez plutôt les lignes. Et vérifiez qu'il apprend, tout simplement : une catégorie n'apprend rien d'une course que vous avez abandonnée, d'une course où moins de trois rivaux de votre catégorie ont signé un tour, tant qu'elle est verrouillée, ou tant qu'**AI difficulty** est sur **Inherited**.
- **« J'ai choisi Easy à la création du profil et l'IA n'a pas changé »** - c'était **Career pace** (le rythme de carrière), pas la difficulté. Il ajuste d'un quart, à la hausse ou à la baisse, l'argent, la REP et l'XP que vous gagnez, il est figé pour la durée de la sauvegarde, et **Settings** l'affiche en lecture seule avec la note *It does not change the AI on track: that one tunes itself to your pace.* L'IA, c'est le bloc **Difficulty** juste au-dessus.
- **« L'agressivité est sur Low et ils me plongent quand même dessus »** - **Low** abaisse l'ensemble du plateau, il ne désarme pas les rivaux agressifs, qui gardent leur caractère. Vérifiez aussi que la course n'était pas un **Superlicense Test**, qui tourne toujours à l'agressivité maximale quel que soit votre réglage.
- **« J'ai réglé les erreurs d'IA au minimum dans le jeu et elles reviennent modifiées »** - le mod écrit ce réglage à chaque course tant qu'**AI difficulty** est sur **Auto** : le maximum jusqu'au niveau 4, un cran en dessous au-delà. **Inherited** vous le rend, avec la difficulté.
- **« Une catégorie affiche un chiffre que je n'ai jamais atteint en course »** - cherchez **SEEDED** et *from the community · not raced yet* sur la ligne. Elle suit votre niveau, plus une correction si cette catégorie en a une. Votre première course y remplace les deux.
- **« La difficulté de la catégorie n'a pas bougé après une course »** - ouvrez **Settings** → **Support** → **View log** et lisez les fichiers du dossier qui s'ouvre. Une course ignorée y consigne pourquoi, et une course qui a bien appris quelque chose y consigne le chiffre d'avant et le chiffre d'après.
- **« J'ai répondu Way too easy et rien ne s'est passé »** - il faut la même réponse extrême deux fois de suite dans la même catégorie. Elle ne fait rien en dehors d'**Adaptive**, rien dans une catégorie que vous n'avez pas encore courue, et rien dans une catégorie verrouillée.
- **« J'ai eu la carte Unusual gap, je l'ai ignorée, et la difficulté n'a pas bougé »** - c'est le résultat prévu. Quand la carte prévient que la course ne comptera pas sans réponse, c'est que rien n'a été appliqué, et le seul bouton qui change quelque chose est **Set it to**.
- **« J'ai verrouillé une catégorie et mon niveau a quand même changé »** - le verrou fige le chiffre propre à cette catégorie. Elle continue de compter dans la moyenne, votre décalage s'applique toujours par-dessus, et les autres catégories continuent d'apprendre.

## Voir aussi

- [**Settings**](FR-Settings)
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

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
