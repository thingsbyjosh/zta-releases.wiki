# L'arbre

L'onglet **Tree** est la carte des catégories de voitures sur lesquelles tourne votre carrière, classées par discipline et par niveau. C'est une carte, pas un menu : rien n'y est cliquable.

## Lire la grille

Les lignes sont les disciplines, toujours dans le même ordre : **Single-seater**, **Touring**, **GT**, **Endurance**, **Entry**, **Offroad**. Les mêmes noms et les mêmes couleurs que le filtre **Discipline** de **Race** (les courses). **Entry** — les karts, les Caterham, les coupes monotypes par lesquelles on débute — est la cinquième ligne, pas la première : cherchez-la vers le bas.

Les colonnes sont les sept niveaux d'une carrière, **L1** à **L7** : **Karting & Club**, **Grassroots**, **Regional**, **National**, **International**, **Professional**, **Works**. Votre propre niveau ressort dans la couleur d'accent en tête de colonne, et toutes les colonnes suivantes sont estompées.

Des cases peuvent être vides. **Endurance** démarre à **L3** et n'a rien avant. **Entry** s'arrête à **L6** et **Offroad** à **L5** : le bout droit de ces deux lignes est donc nu.

Chaque carte est une catégorie. Elle porte le nom de la catégorie et une étiquette **DLC** violette quand cette catégorie est du contenu payant. Certaines cartes portent aussi un petit nombre à droite : le nombre de voitures de la catégorie. Ce compte vient du catalogue de jeu que l'app construit quand AMS2 tourne ; sur une installation neuve, aucune carte n'affiche donc de nombre. Dans tous les cas, il est purement informatif.

## Votre niveau, et la barre au-dessus de la grille

La barre affiche **Ladder progress** à gauche et, à droite, **Unlocked to L3 · Regional · Next L4** — votre niveau avec son nom, et celui d'après. Au **L7**, la moitié **Next** disparaît, puisqu'il n'y a rien au-dessus. En dessous, sept segments se remplissent jusqu'à votre position.

Votre niveau monte avec l'XP et rien ne le fait redescendre. Courir à votre niveau ou au-dessus rapporte l'XP qui le fait bouger ; s'installer dans une catégorie bien en dessous de vous n'en rapporte presque pas. L'arbre ne fait que dessiner le résultat : aucune commande de cet écran ne change quoi que ce soit.

Les cartes estompées, c'est tout le sens du mot « verrouillé » ici : leur niveau est au-dessus du vôtre. Une carte ne porte aucune autre condition, et aucune carte ne dit ce qu'elle réclame.

## Déverrouillé ne veut pas dire accessible

Une carte vive et déverrouillée n'est pas la promesse que vous pouvez aller la courir. C'est dans **Race** que les vrais verrous apparaissent. Trois d'entre eux peuvent bloquer une catégorie que votre niveau a pourtant ouverte :

- **By invitation**, grisé et non cliquable. Le survol indique *Closed grid — teams hire from the Market. Sign a contract to race here.* Louer ou acheter la voiture vous-même ne vous y fait pas entrer, et **NEXT AVAILABLE** ne vous posera jamais sur une de ces manches tant que vous n'avez pas de contrat dans ce championnat.
- **Requires superlicense**. Le championnat exige un permis que vous n'avez pas obtenu. Cet insigne-là est cliquable et vous emmène au **SUPERLICENSE TEST** qui l'ouvre.
- **Requires DLC**, suivi du nom du pack. Vous ne possédez pas le contenu sur lequel tourne la manche.

Les catégories patrimoniales fonctionnent à l'envers. Un championnat d'avant 2000 ignore complètement votre niveau et vous demande à la place de posséder l'une de ses voitures — c'est dans [**Memories**](FR-Memories) que l'on entre.

Le verrou DLC mérite d'être distingué de l'étiquette portée par la carte. L'étiquette **DLC** d'une carte de l'arbre signifie *cette catégorie est du contenu payant*. Elle ne vérifie jamais si vous le possédez, et elle reste donc affichée dans tous les cas. Pour savoir ce que vous avez réellement, ouvrez **Settings** (les réglages) → **Content & DLC** → **Manage** : chaque pack y est indiqué **Detected** ou **Not detected**.

## Pourquoi Race et l'arbre ne sont pas d'accord sur les disciplines

Parce qu'ils étiquettent deux choses différentes.

Une carte de l'arbre est une **catégorie de voitures** — le regroupement de voitures propre au jeu. Une ligne dans **Race** est un **championnat** — un nom, un calendrier, un règlement et une grille que le mod construit par-dessus l'une de ces catégories. Une catégorie peut porter plusieurs championnats, et la discipline se décide séparément de chaque côté : par catégorie sur l'arbre, par championnat dans **Race**.

La plupart concordent. Voici celles qui ne concordent pas :

| Carte sur l'arbre | Sa ligne ici | Les championnats qu'elle fait tourner | Leur discipline dans **Race** |
|---|---|---|---|
| **Copa Truck** | GT | **Copa Truck Brasil**, **British Truck Championship**, **FIA European Truck (ETRC)** | Touring |
| **GTE** | GT | **WEC LMGTE Pro** | Endurance |
| **Sprint Race** | Offroad | **Sprint Race Brasil** | Touring |
| **Garage 56 Le Mans 2023** | Endurance | **Garage 56 Le Mans 2023** | Touring |
| **Copa Uno** | Entry | **Copa Uno**, **Copa Uno LATAM**, **Copa Uno Europa** | Touring |

La conséquence pratique se voit dans le filtre **Discipline** de **Race** : cochez **GT** et les manches de camions n'y sont pas, parce que **Race** les range sous **Touring**. Quand les deux divergent, c'est **Race** qui décide de ce dans quoi vous pouvez entrer et de la façon dont c'est filtré. La ligne de l'arbre est une décision de classement portant sur la voiture, et elle ne change rien d'autre.

Les noms diffèrent pour la même raison. Une carte annonce **Stock USA Gen 3** ; **Race** et **Championships** appellent les mêmes voitures **NASCAR NextGen**. Une carte annonce **Formula Hybrid Gen 2** ; le championnat, lui, s'appelle **F1 2019 (Hybrid Gen2)**. Si un championnat que vous courez n'apparaît nulle part sur l'arbre, cherchez la voiture plutôt que le titre.

## Les deux insignes du coin

**LEGACY**, avec la phrase *Relive your bloodline*, est un emplacement réservé. Il n'y a rien derrière et il ne répond pas aux clics.

À côté se trouve un insigne intitulé **RATING TIER**, avec un point coloré et l'un de ces six noms : **Unknown**, **Prospect**, **Known**, **Established**, **Star**, **Legend**. Ces six noms sont les paliers de réputation — les mêmes que la pastille ★ du **Hub** (l'accueil) et que le grand nom de palier de **Market** (le marché). L'insigne suit donc vos points de réputation, quoi qu'en dise son étiquette.

La barre du haut porte l'image inversée de la même erreur. Sous votre nom, l'app affiche **REP** et un nombre à quatre chiffres, et **ce nombre est votre Rating, pas vos points de réputation**. Le Rating est votre niveau sportif et démarre à 1250 ; la réputation est votre notoriété publique, comptée en points, et démarre à 0. Ils bougent pour des raisons différentes et ne sont pas interchangeables. Les deux étiquettes sont posées sur le mauvais nombre, et celle du **REP** sera corrigée. En attendant, lisez le coin comme votre Rating et cet insigne comme votre palier de réputation. [Glossaire](FR-Glossary) démêle les deux nombres en détail.

## Si quelque chose cloche

- **« Race dit que cette série est Touring et l'arbre l'a rangée en GT »** - c'est la distinction entre catégories et championnats expliquée plus haut. **Race** décide de ce dans quoi vous entrez et du comportement du filtre **Discipline** ; la ligne de l'arbre, non.
- **« Une carte est grisée et rien ne me dit pourquoi »** - elle se trouve à un niveau supérieur au vôtre. C'est la seule chose qui estompe une carte ici. Regardez la barre pour **Unlocked to L{n}** et faites-la monter avec de l'XP.
- **« Une carte est vive mais Race refuse de me laisser partir »** - lisez l'insigne de la manche : **By invitation** exige un contrat signé avec une équipe, **Requires superlicense** exige le permis, **Requires DLC** exige le pack.
- **« La bulle du tutoriel dit que les cartes verrouillées affichent ce qu'elles réclament »** - c'est faux. Une carte estompée ne porte aucun texte de condition, et la condition est toujours la même : votre niveau.
- **« La bulle du tutoriel au-dessus de la barre dit que les superlicences débloquent l'étape suivante »** - c'est faux. Une superlicence ouvre un championnat, pas un niveau. Seule l'XP fait bouger votre niveau.
- **« Je ne trouve nulle part sur la grille le championnat que je cours »** - les cartes portent le nom de la catégorie de voitures, pas celui du championnat. Cherchez la voiture.
- **« Les cartes n'affichent aucun nombre de voitures »** - l'app n'a pas encore de catalogue de jeu. Lancez AMS2 une fois avec le mod rattaché. Rien sur cet écran ne dépend de ce nombre.
- **« Cliquer sur une carte ne fait rien »** - c'est normal, ce n'est pas un lien. On entre en course depuis **Race**, et on lit le calendrier, le règlement et les points d'un championnat dans **Championships** (les championnats).
- **« Les dernières colonnes sont coupées à droite »** - la grille a une largeur minimale. Faites-la défiler latéralement, ou maintenez Ctrl et appuyez sur la touche moins pour rétrécir l'app jusqu'à ce que le L7 tienne. Ctrl et 0 remettent l'échelle à 100 %.
- **« No ladder data yet. »** - l'écran n'a aucune carrière à lire. Chargez ou créez un profil de pilote et revenez.

## Voir aussi

- [L'échelle et l'accès aux séries](FR-The-Ladder-And-Series-Access)
- [Race](FR-Race)
- [Championships](FR-Championships)
- [Superlicences](FR-Superlicenses)
- [Les DLC et le contenu manquant](FR-DLC-And-Missing-Content)
- [**Memories**](FR-Memories)
- [Glossaire](FR-Glossary)

---

[English](Tree) · [Español](ES-Tree) · [Português](PT-Tree) · [Italiano](IT-Tree) · [Deutsch](DE-Tree) · **Français** · [Русский](RU-Tree) · [한국어](KO-Tree)

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
