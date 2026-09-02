# **Skins**

L'onglet qui liste les packs de livrées pour Automobilista 2, vous dit lesquels votre jeu possède déjà, et installe celui que vous déposez sur la fenêtre.

## Ce qu'est cet écran

**Skins** se trouve entre **Garage** et **Settings** dans la colonne de gauche. La légende au-dessus du titre indique encore **SETTINGS · CONTENT**, reste de l'époque où cet écran vivait dans **Settings** ; c'est aujourd'hui un onglet à part entière.

Le titre est **Recommended liveries**, et la ligne en dessous — **install opens the entry on overtake.gg — auto-download coming later** — résume honnêtement l'écran : l'installation ouvre la fiche du pack sur overtake.gg, le téléchargement automatique viendra plus tard. Il fait deux choses : il vous indique des packs qui valent le détour, et il décompresse dans votre jeu un pack que vous avez déjà téléchargé. La grille est une sélection que nous tenons à jour, pas une recherche de tout ce qui a été publié.

Rien ici ne coûte de crédits. Pendant la lecture de la liste, vous obtenez **Loading…** au milieu de l'écran.

## Lire une carte

Chaque carte correspond à un pack.

L'image est une voiture du pack, et pas toujours la vedette. Elle est choisie parmi les voitures couvertes par le pack, en privilégiant celles dont une photo existe sur votre PC ; les voitures de sécurité, d'ouverture et médicales sont écartées tant qu'une autre voiture fait l'affaire, ce qui explique qu'un pack qui en contient une ne se présente pas avec. Dans le coin supérieur gauche figure la classe en capitales — **GT3 GEN 2**, **LMDH**, **F-RETRO GEN 1** — avec **+1** ajouté quand le pack couvre une seconde classe.

Sous l'image : le titre, puis le nombre de livrées et l'auteur, sous la forme **36 liveries · by {author}**. Une ressource qui est une peinture unique plutôt qu'un pack indique **individual livery** à la place du décompte.

En dessous, une rangée de pastilles. Un pack couvrant plusieurs classes reçoit une pastille par classe. Puis la saison, en général une année et parfois une plage comme **1997-1998** ; un ensemble qui n'est pas rattaché à une saison, ou pas rattaché au réel du tout, porte un mot à la place.

La bande du bas de la carte :

| Ce que vous voyez | Ce que cela veut dire |
|---|---|
| **INSTALL ↗** | Votre jeu ne l'a pas. Le bouton ouvre la fiche du pack sur overtake.gg, où vous téléchargez le fichier vous-même. |
| **OPENED ✓** | Vous avez déjà cliqué sur ce bouton pendant cette visite. C'est un rappel, pas un état : quittez l'onglet et il redevient **INSTALL ↗**. |
| **28/28** et **INSTALLED** | Votre jeu possède ce pack. Le chiffre vert est le nombre de ses livrées retrouvées, sur le nombre qu'il contient. |
| **NO PREVIEW** sur un losange | Aucune photo n'existe pour cette voiture sur votre PC. Le pack va bien ; c'est l'image qui manque. |

## Trouver un pack

Le champ de recherche, **Search liveries, teams, series…**, cherche dans le titre du pack, l'auteur et la classe. Tapez `gt3` et tous les packs GT3 répondent.

Les boutons à côté filtrent par classe : **ALL**, puis un bouton par classe présente dans la liste. À droite, **{shown} of {total}** compte ce qui est affiché face à ce que les filtres ont laissé. **No results** remplace la grille quand rien ne correspond, et un bouton **Load more** apparaît sous la grille quand la liste filtrée dépasse une page.

Les packs que votre jeu possède déjà sont remontés en tête ; les autres suivent par titre.

## Récupérer le fichier

L'application ne télécharge encore rien pour vous. **INSTALL ↗** ouvre la fiche du pack sur overtake.gg dans votre navigateur, et vous y récupérez l'archive à la main.

## L'installer

La bande sous le titre indique **Drag a skin pack (.zip / .rar / .7z) here to install it** et, en dessous, **You can drop the file anywhere in this window** — faites glisser un pack ici pour l'installer, et vous pouvez le déposer n'importe où dans la fenêtre. Cette seconde ligne est littérale : tant que vous êtes sur cet onglet, n'importe quel endroit de la fenêtre fonctionne. Faites glisser le fichier et la bande s'allume et devient **Drop to install**. Déposez un fichier à la fois : si vous en faites glisser plusieurs d'un coup, seul le premier est lu, et pendant qu'une installation tourne, un nouveau dépôt est ignoré.

Un panneau prend la main, intitulé **Install skin pack** :

1. **Analyzing pack…** pendant que l'archive est décompressée dans un dossier temporaire. Rien n'a encore été écrit dans votre jeu.
2. **{n} cars in this pack**, puis une ligne par voiture avec **{n} liveries** à côté. Ces lignes emploient les noms internes du jeu, comme `bmw_m4_gt3`, ce qui vous permet de vérifier que le pack couvre bien la voiture voulue.
3. Si l'archive contient aussi des pilotes IA : **This pack also bundles AI drivers — only the skins are installed; your career manages the drivers.** Seuls les skins sont installés ; les pilotes restent gérés par votre carrière.
4. **Install** écrit le pack. **Cancel**, ou un clic hors du panneau, le jette — mais pas pendant qu'il travaille.
5. **Installing {n} cars…**, puis **Installed · restart AMS2 to see it** en vert, à l'extrémité droite de la bande de dépôt.

Ce qui est copié, ce sont les dossiers de voitures situés sous l'arborescence `Overrides` de l'archive, vers le dossier `Vehicles\Textures\CustomLiveries\Overrides` de votre installation d'AMS2, un dossier par voiture. Tout ce que l'archive garde en dehors de cette arborescence reste dans l'archive : fichiers « lisez-moi », captures d'écran et surtout les fichiers de pilotes IA du pack, qui entreraient en conflit avec les grilles écrites par votre carrière. Chaque installation est consignée dans le journal d'activité, elle apparaît donc dans un rapport de bug : **Settings** → **Support** → **Activity log** → **View log**.

**Install** n'apparaît que si l'archive ressemble à un pack de livrées. Sinon, le panneau le dit et votre seule sortie est **Cancel**.

La décompression a besoin de 7-Zip. L'application en embarque une copie et se rabat sur celle déjà présente sur votre PC. Quand ni l'une ni l'autre n'est là, vous obtenez **Unpacking the file needs 7-Zip, and it was not found on this PC. Install it and drop the pack again.**, avec un bouton **Get 7-Zip** qui ouvre la page de téléchargement dans votre navigateur. Rien n'a été écrit ; déposez le pack à nouveau une fois 7-Zip installé.

## Relancez le jeu, puis regardez de nouveau

Automobilista 2 lit les livrées à son démarrage, et le mod aussi. Installez un pack en cours de session et le jeu où vous êtes ne l'a pas vu. C'est tout ce que veut dire **Installed · restart AMS2 to see it**.

Relancez le jeu et trois choses arrivent ensemble : les voitures portent la nouvelle peinture en piste, la carte passe ici à **INSTALLED** avec son décompte, et les vraies photos commencent à remplacer celles d'origine. Ces photos sont construites en arrière-plan à partir des images d'aperçu du pack dès que l'application se reconnecte au jeu, et les écrans basculent d'eux-mêmes — la carte ici, **Garage**, le sélecteur **LIVERY** de la préparation de course, **Memories**. Les offres dans **Market** et les cartes de baquet dans **Paddock** continuent d'afficher la peinture d'origine ; seule l'image y est périmée, la voiture et le baquet derrière elle sont les bons.

Une peinture dont le fichier de remplacement ne déclare aucune image d'aperçu ne donne rien à dessiner à l'application : elle garde donc la photo d'origine pendant que la voiture en piste porte la vôtre.

## Ce qu'un pack change, et ce qu'il ne change pas

Il change l'apparence des voitures. C'est tout.

En piste, la grille reprend les vrais noms portés par ces peintures, et chaque pilote se retrouve dans la voiture qui porte son nom — fini le pilote découvert aux couleurs d'une équipe rivale parce que l'emplacement d'origine tombait là. Les pilotes que votre carrière a déjà déplacés font exception : dès que le marché installe quelqu'un dans un baquet, il conserve la voiture de ce baquet, parce que ce transfert est précisément ce que vous devez voir.

Un pack ne renomme pas les équipes, ne change pas ceux qui s'alignent à côté de vous, n'ajoute ni ne retire de voitures ou de peintures, et ne touche ni à vos crédits, ni à votre **Rating**, ni à vos points de réputation. Ces deux derniers sont justement le duo que l'application rend facile à confondre : le nombre à quatre chiffres derrière l'étiquette **REP** du coin supérieur droit est votre **Rating**, pas vos points de réputation. L'étiquette est mal placée et elle sera corrigée — [Glossaire](FR-Glossary) met les deux nombres côte à côte.

Les packs que vous avez installés à la main, hors de cet écran, comptent exactement pareil. Le mod lit le dossier de livrées du jeu, pas ce catalogue : tout ce qui s'y trouve apparaît donc dans les photos et dans les noms de la grille. Ce qu'il ne fera pas, c'est allumer une carte ici, car il n'existe peut-être pas de carte pour ce pack. [Les livrées et les packs de skins](FR-Skins-And-Liveries) traite de vos propres peintures et de ce qu'est une livrée à l'intérieur de votre carrière.

## Ce que vérifie réellement le badge INSTALLED

Il est strict à dessein. Un pack n'est considéré comme présent que si les peintures de votre jeu portent exactement les noms qu'il livre, exactement aux emplacements où il les livre. C'est pour cela que le décompte peut afficher **19/28** : dix-neuf de ses livrées sont en place et neuf ne le sont pas, en général parce qu'un pack plus récent pour la même voiture en a écrasé une partie.

Deux packs pour une même voiture partagent souvent quelques noms — même pilote, même numéro, deux saisons d'écart. Un nom partagé est attribué à celui des deux qui correspond au plus grand nombre de peintures réellement présentes dans votre jeu, c'est-à-dire celui que vous avez installé ; l'autre n'a plus rien à revendiquer et reste sans badge. C'est pour cela qu'installer un pack 2025 n'allume pas celui de 2024.

Lisez le décompte, pas le badge. **19/28** vous dit exactement jusqu'où le pack est allé.

## Retirer un pack

Il n'y a pas de bouton de désinstallation ici. Supprimez le dossier de la voiture dans `Vehicles\Textures\CustomLiveries\Overrides`, au sein de votre installation d'AMS2, et relancez le jeu ; la voiture retrouve ses peintures d'origine.

**Restore originals**, en bas à gauche de l'écran où se trouve le bouton **Play**, est autre chose. Il vous rend vos propres fichiers de grille IA et retire ceux que le mod écrit. Il ne touche pas aux livrées installées.

## Si quelque chose semble anormal

- **« J'ai installé un pack et les voitures sont identiques »** - Automobilista 2 lit les livrées au démarrage. Fermez le jeu et relancez-le avec **Play**, dans le panneau **Session** de **Hub**.
- **« J'ai relancé et la carte ne dit toujours pas INSTALLED »** - les peintures de votre jeu ne portent pas les noms livrés par ce pack. Vérifiez que vous avez déposé la bonne archive, et qu'un second pack pour la même voiture n'est pas passé par-dessus.
- **« Il affiche 12/31 au lieu de 31/31 »** - seules certaines livrées de ce pack sont en place. La cause habituelle est un autre pack pour la même voiture installé après.
- **« J'ai deux packs pour une voiture et un seul dit INSTALLED »** - le badge va à celui qui correspond au plus grand nombre de vos peintures. C'est celui que votre jeu utilise.
- **« Il dit que le fichier ne ressemble pas à un pack de skins AMS2 »** - il n'y a pas d'arborescence `Overrides` à l'intérieur. Certains téléchargements ne sont qu'un « lisez-moi » ou un manuel, et d'autres emballent une seconde archive ; décompressez celle-là vous-même et déposez le fichier intérieur.
- **« Unpacking the file needs 7-Zip »** - pressez **Get 7-Zip**, installez-le, puis faites glisser le pack à nouveau. Rien n'a été écrit dans votre jeu.
- **« Couldn't install: game install path not configured »** - l'application ne sait pas où vit AMS2. Ce dossier se choisit une fois, dans l'assistant de premier lancement. Voir [Se raccrocher à AMS2](FR-Linking-With-AMS2).
- **« J'ai déposé le fichier et rien ne s'est passé »** - il doit s'agir d'un **.zip**, d'un **.rar** ou d'un **.7z**, et vous devez être sur l'onglet **Skins**. Les autres onglets n'écoutent pas.
- **« La carte affiche NO PREVIEW »** - aucune photo de cette voiture n'existe sur votre PC. **Settings** → **Game assets** → **Regenerate** construit celles qui manquent à partir de votre propre installation d'AMS2. Si la voiture appartient à un DLC que vous n'avez pas, il n'y a rien à construire : voir [Les DLC et le contenu manquant](FR-DLC-And-Missing-Content).
- **« La carte montre une voiture qui n'est pas dans le titre »** - la photo est une voiture du pack parmi d'autres, choisie parce qu'elle a une image. Ouvrez la fiche du pack pour voir l'ensemble.
- **« La pastille d'année indique varios ou ficticio »** - le pack n'est pas rattaché à une seule saison : plusieurs années (*varios*), ou des livrées fictives (*ficticio*). Le catalogue porte ces deux mots sans les traduire.
- **« Toute la grille affiche No results alors que je n'ai rien tapé »** - le catalogue ne s'est pas chargé. Pressez **ALL** pour effacer le filtre de classe ; s'il reste vide, signalez-le avec le journal issu de **Settings** → **Support**.
- **« La bulle du tutoriel dit que je peux acheter des livrées ici »** - la bulle **Catalog** se trompe ; rien ne s'achète sur cet écran. Choisir la peinture que porte votre voiture est gratuit, sur l'écran de préparation. Ce qui coûte des crédits là-bas, c'est la voiture. Voir [L'écran de préparation de course](FR-Pre-Race).
- **« La légende dit SETTINGS · CONTENT alors que je ne suis pas dans Settings »** - étiquette périmée. Cet écran vivait autrefois là-bas.
- **« Mes rivaux sont sortis avec des noms génériques après l'installation d'un pack »** - le pack a renommé des emplacements sur lesquels la grille comptait, et le jeu a supprimé l'entrée de grille de cette voiture sans rien dire. [Rivaux et grilles](FR-Rivals-And-Grids) explique quoi faire.

## Voir aussi

- [Les livrées et les packs de skins](FR-Skins-And-Liveries)
- [**Garage**](FR-Garage)
- [L'écran de préparation de course](FR-Pre-Race)
- [Rivaux et grilles](FR-Rivals-And-Grids)
- [Glossaire](FR-Glossary)
- [**Settings**](FR-Settings)
- [Se raccrocher à AMS2](FR-Linking-With-AMS2)
- [Les DLC et le contenu manquant](FR-DLC-And-Missing-Content)

---

[English](Skins) · [Español](ES-Skins) · [Português](PT-Skins) · [Italiano](IT-Skins) · [Deutsch](DE-Skins) · **Français** · [Русский](RU-Skins) · [한국어](KO-Skins)

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
