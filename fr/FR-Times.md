# Temps de course

Le journal de toutes les courses que vous avez disputées et, derrière chaque ligne, la grille complète avec ses temps au tour.

## Le journal

L'onglet **Times** (les temps) s'ouvre sur **Race Times**, une ligne par course, la plus récente en haut. La phrase sous le titre vous dit ce que vous pouvez en faire : **Your best lap and race time per race** quand les lignes ne sont qu'un relevé, **Open a race for the full grid** dès qu'au moins l'une d'elles peut être ouverte.

| Colonne | Ce qu'elle montre |
|---|---|
| **DATE** | La date de carrière à laquelle vous avez couru : jour et mois, puis l'année. |
| **TRACK** | Le circuit et son tracé, tels que les nomme Automobilista 2. |
| **CLASS** | La catégorie que vous pilotiez, avec un point coloré pour sa discipline. |
| **RESULT** | **P{position} / {field}**, en or pour une victoire et en cyan pour un podium, ou **DNF**. |
| **BEST LAP** | Votre propre meilleur tour de cette course, au millième. |
| **RACE TIME** | Votre total, c'est-à-dire la somme de vos tours. |

Le violet de **BEST LAP** est la couleur de cette colonne, pas une affirmation que ce tour a été le plus rapide de la course. Le violet ne signifie « meilleur tour » qu'à l'intérieur d'une grille ouverte.

Une course arrive ici quand l'app la comptabilise : ce que vous voyez dans cette liste est donc le même résultat que celui affiché sur **Results**. Quitter une course avant la fin de la vôtre n'écrit strictement rien, et elle n'atteint donc jamais le journal. Rentrer au garage n'est pas la même chose : c'est comptabilisé, et cela arrive ici en **DNF**.

Le journal court d'une saison à l'autre et d'une série à l'autre : c'est l'année de la colonne **DATE** qui sépare 2026 de 2027, et il n'y a pas de filtre. Il conserve les 80 dernières courses et écarte la plus ancienne quand une nouvelle fait déborder la liste : une première saison finit donc par tomber par le bas. Il vit dans votre sauvegarde, et chaque profil de pilote a donc le sien.

Quand rien n'est encore consigné, l'écran affiche **No races yet. Run a race to log your times.**

## Ouvrir une course

Une ligne que vous pouvez ouvrir porte un **›** à droite, et le pointeur devient une main au-dessus. Cliquez, ou placez-vous dessus et appuyez sur Entrée. Les lignes sans flèche n'ont pas de grille enregistrée : la course s'est déroulée avant que l'app ne conserve les lignes pilote par pilote, ou bien l'app n'a pas pu lire le plateau au moment de la comptabiliser. Dans les deux cas, elles resteront à jamais une simple ligne.

Le détail s'ouvre avec la catégorie, le circuit, la date, votre résultat et votre temps de course en haut, et **← BACK** à droite. En dessous se trouve le plateau complet.

| Colonne | Ce qu'elle montre |
|---|---|
| **POS** | La place à l'arrivée, ou **DNF** pour une voiture non classée. |
| **DRIVER** | Le nom du pilote. Votre ligne est celle qui est teintée. |
| **CLASS** | La catégorie dans laquelle roulait cette voiture, avec le point de sa discipline. La même pour toutes les lignes dans une course à une seule catégorie. |
| **LAPS** | Les tours bouclés. |
| **BEST LAP** | Le meilleur tour de ce pilote. Le meilleur tour absolu de la course est imprimé en violet. |
| **RACE TIME** | La somme des tours de ce pilote. |
| **GAP** | L'écart au vainqueur. |

Les lignes se rangent dans l'ordre où le jeu les a classées, abandons compris : une voiture arrêtée au troisième tour reste donc là où le jeu l'a mise, plutôt que d'être renvoyée en bas.

Deux remarques sur **RACE TIME** dans ce tableau. C'est une somme de tours, pas un chronomètre, et c'est pourquoi une voiture ayant bouclé moins de tours peut afficher un nombre plus petit que le vainqueur : comparez les lignes avec **GAP**, jamais avec **RACE TIME**. Et un tiret signifie que l'app n'a aucun total pour cette voiture, parce qu'elle ne lui a jamais compté un tour bouclé. Un abandon dès le premier tour ressemble à cela, tout comme une vieille course consignée avant que l'app ne conserve les totaux de l'IA.

Votre ligne porte le nom actuel de votre carte de pilote. Renommez votre pilote et toutes les anciennes courses du journal se renomment avec vous, parce que le journal est votre palmarès et non une transcription.

## La colonne GAP, et les lignes qui affichent —

**GAP** se lit de trois façons : un temps pour une voiture dans le tour du vainqueur, **+N L** pour une voiture à N tours, et **—** quand il n'y a pas de valeur fiable. La ligne du vainqueur affiche un tiret, et chaque abandon aussi. Le pied de tableau rappelle la règle : *Race time = sum of laps · gap to the winner (laps down shown as +N L)*.

Le tiret des autres lignes demande une explication. Votre course est comptabilisée dès que deux conditions sont vraies en même temps : vous êtes sorti de la voiture, et le vainqueur a franchi la ligne. C'est normalement le moment où vous franchissez vous-même la ligne, alors qu'une partie du plateau boucle encore son dernier tour. Ces voitures sont enregistrées avec un tour de moins que là où elles vont finir.

Comptez les tours naïvement à cet instant et tout le monde derrière vous semble avoir un tour de retard, ce qui n'a aucun sens. L'app enregistre donc aussi si chaque ligne était un résultat définitif ou une voiture encore en piste, et elle refuse de déclarer une voiture doublée sur la foi d'un tour qu'elle n'avait pas fini. Une voiture encore en piste et à un tour du vainqueur sur le papier reçoit un tiret, parce qu'elle était dans le tour du vainqueur dans la vraie course. Une voiture encore en piste et à deux tours reçoit **+1 L**, le chiffre honnête. Les voitures ayant déjà pris le drapeau sont comptées directement.

Un tiret signifie donc « pas d'écart fiable ici », jamais « doublée ». Les courses consignées avant que l'app ne fasse cette distinction sont relues avec la même prudence : mettre à jour corrige donc aussi les anciennes lignes de votre journal, en transformant un **+1 L** erroné en tiret.

## Les courses multiclasses

Dans une course multiclasse, le **RESULT** de la liste est votre place dans votre propre catégorie, sur la taille de votre propre catégorie. La grille que vous ouvrez, elle, est le plateau entier, toutes catégories confondues, classé au général. Les deux sont censés diverger : quatrième de catégorie peut être douzième sur la route.

Chaque ligne de la grille porte sa propre catégorie avec son propre point coloré, ce qui rend les catégories faciles à distinguer. **GAP** se mesure par rapport au vainqueur absolu de la course, pas au vainqueur de chaque catégorie : la voiture de tête d'une catégorie plus lente affiche donc un vrai retard plutôt qu'un tiret.

## Ce que cet écran ne porte pas

Les points de championnat, l'argent, les primes de sponsors et les variations de classement n'y sont pas. Cela se trouve sur **Results** pour la course concernée et dans **Championships** (les championnats) pour la saison. Ici, il n'y a que le relevé sportif : qui a fini où, dans quoi, et à quelle vitesse.

Il n'y a aucun détail tour par tour. **BEST LAP** est le meilleur tour signé par chaque pilote, et le journal ne va pas plus loin.

Si une course ouverte affiche **No per-driver data for this race.**, c'est qu'elle a été consignée sans sa grille et que seule la ligne de synthèse a survécu.

## Le nombre du coin en haut à droite

Sur cet écran comme sur tous les autres, le coin supérieur droit affiche votre nom, avec l'étiquette **REP** et un nombre à quatre chiffres en dessous. Ce nombre est votre **Rating**, pas vos points de réputation. L'étiquette est mal placée, et elle sera corrigée. En attendant, lisez ce coin comme votre Rating.

**Times** ne montre ni l'un ni l'autre. Votre classement course après course est tracé sur **Profile** (votre fiche), sous **Career arc**, à partir du journal même que liste cet écran.

## Si quelque chose cloche

- **« Tout le monde derrière moi est marqué comme doublé. »** Cela ne devrait pas être le cas, et un tiret dans **GAP** ne dit pas cela : il signifie que l'app n'a pas pu mesurer l'écart de façon sûre. Un vrai **+1 L** sur des voitures arrivées juste derrière vous relève de l'ancien comportement ; mettez à jour, et les anciennes lignes de votre journal se liront correctement elles aussi.
- **« Cette ligne refuse de s'ouvrir. »** L'absence de flèche signifie qu'aucune grille n'a été enregistrée pour cette course, soit parce qu'elle est antérieure à la conservation des lignes pilote par pilote, soit parce que le plateau n'a pas pu être lu au moment de la comptabiliser. Rien ne les ramènera pour cette course-là.
- **« L'écran dit No races yet alors que j'ai couru. »** Ce message couvre à la fois un journal vide et une sauvegarde que l'app n'a pas réussi à lire. Vérifiez que le bon profil est chargé et que le **Hub** (l'accueil) affiche bien votre carrière ; si c'est le cas et que **Times** reste vide, **Settings** (les réglages) → **Support** → **Activity log** en dit la raison.
- **« Une voiture classée derrière moi a un RACE TIME inférieur au mien. »** Elle a bouclé moins de tours. Le temps de course est la somme des tours d'un pilote : il ne se compare donc qu'entre voitures ayant couvert la même distance. C'est **GAP** qui compare.
- **« Mon meilleur tour ici n'est pas celui dont je me souviens. »** L'app ne chronomètre pas vos tours. Elle enregistre le meilleur tour qu'Automobilista 2 attribue à chaque pilote : ce que le jeu considère comme un tour valable est donc ce qui arrive ici. Seuls les tours de la course comptent : un tour plus rapide signé aux essais ou en qualification reste dehors.
- **« Mes premières courses ont disparu. »** Le journal conserve les 80 dernières. Les plus anciennes tombent à mesure que de nouvelles arrivent.
- **« Le nom du circuit se lit bizarrement. »** Le circuit et le tracé viennent directement d'Automobilista 2 : un tracé dont le nom comporte une année arrive donc avec l'année accrochée.
- **« Le BEST LAP d'un pilote affiche —. »** Le jeu n'a jamais crédité cette voiture d'un tour de course valable, et c'est à cela que ressemble ici un abandon précoce.
- **« Mes anciennes courses affichent mon nouveau nom de pilote. »** C'est voulu. Le journal suit votre identité actuelle au lieu de figer le nom que vous portiez à l'époque.

## Voir aussi

- [Lire vos résultats](FR-Reading-Your-Results)
- [Championships](FR-Championships)
- [Le Hub](FR-Hub)
- [**Profile**](FR-Profile)
- [Glossaire](FR-Glossary)
- [Où vit votre sauvegarde](FR-Where-Your-Save-Lives)
- [Dépannage](FR-Troubleshooting)
- [Limites connues](FR-Known-Limitations)

---

[English](Times) · [Español](ES-Times) · [Português](PT-Times) · [Italiano](IT-Times) · [Deutsch](DE-Times) · **Français** · [Русский](RU-Times) · [한국어](KO-Times)

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
