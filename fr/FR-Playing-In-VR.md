# Jouer en VR

La même carrière, vécue depuis le casque : l'application est dessinée en panneau flottant devant vous, vous cliquez dessus du regard ou en pointant, et il s'efface quand vous roulez.

## Le réglage qui vous met en VR n'est pas celui qui s'appelle VR overlay panel

Ces deux-là sont confondus en permanence, alors autant commencer par là.

**Game launch mode** (le mode de lancement du jeu) est celui qui vous met en VR. Réglez-le sur **VR** et **Play** démarre Automobilista 2 en réalité virtuelle. Laissé sur **Flat**, le jeu s'ouvre sur votre écran, quoi que vous changiez ailleurs.

**VR overlay panel** (le panneau flottant de l'application dans le casque) ne décide que d'une chose : que l'application soit dessinée ou non à l'intérieur du casque. Désactivez-le et le jeu tourne toujours en VR, exactement comme avant — l'application reste simplement sur votre écran et vous relevez le casque pour vous en servir. Votre carrière, vos grilles et vos résultats sont identiques dans les deux cas. Le réglage se décrit lui-même : *Show a floating panel with the app inside the headset when you play in VR, with a pointer to click on it. Works the same on SteamVR and on Oculus. It deploys in the menus and retracts while you drive. Takes effect the next time you launch the game.*

Les deux vivent sur l'écran **Play**, sous le bouton. La ligne **Game launch mode** propose **Flat** et **VR** ; appuyer sur **VR** déplie en dessous un bloc avec le runtime, le réglage du panneau, sa taille, sa distance et sa touche de validation. **Settings** → **App preferences** a aussi une ligne **Game launch mode**, mais ce sont là quatre boutons à plat — **Flat**, **SteamVR**, **Oculus VR**, **Choose in Steam** — et rien sur le panneau. Le panneau et ses réglages n'existent qu'à côté de **Play**.

## Choisir un runtime

Avec **VR** sélectionné, **VR runtime** en propose trois, chacun avec sa ligne :

| Option | Ce que l'application en dit |
|---|---|
| **SteamVR** | **Any headset — recommended**, marqué **Experimental** |
| **Oculus VR** | **Native Meta/Oculus (Link) — lower latency**, marqué **Experimental** |
| **Choose in Steam** | **Opens Steam's launch picker — OpenXR, motion rigs, OpenComposite** |

Ce choix dit à Steam comment démarrer le jeu. Il ne décide pas entièrement du chemin par lequel le jeu rend ensuite l'image : sur un Quest, une session câblée et une session sans fil peuvent aboutir à deux chemins différents depuis la même option. Ce n'est pas grave. Il existe deux versions du panneau dans le casque, une par chemin, et l'application passe la main à celle que votre session utilise réellement. De l'intérieur du casque, vous ne pouvez pas les distinguer, et vous n'êtes pas censé avoir à le faire.

**Choose in Steam** est l'exception qu'il faut connaître. Elle confie la décision à la fenêtre de lancement de Steam, qui est la seule voie vers l'entrée OpenXR d'AMS2 — celle dont ont besoin les outils de compensation pour cockpits dynamiques. Comme l'application ne peut pas savoir ce que vous avez cliqué dans cette fenêtre, elle n'arme rien dans le casque pour ce mode : ni panneau, ni clavier à l'écran, ni écran de lancement de course. Cela veut dire aussi que **Play** peut rester sur **AMS2 didn't start in time.** pendant que le sélecteur de Steam attend une réponse que personne ne lui a donnée. Répondez au sélecteur et l'application se raccroche quand même.

## Être raccroché et avoir un panneau sont deux choses différentes

**Connected**, sur l'écran **Play**, veut dire que l'application et le jeu se sont trouvés. Cela ne dit rien du casque : **Connected** avec un casque vide n'est donc pas une contradiction.

Le panneau démarre quand vous appuyez sur **Play**, pas quand vous ouvrez l'application. C'est délibéré : une application ouverte avant que vous n'ayez mis le casque ne trouverait aucun casque, échouerait une fois, et vous laisserait sans rien pour le reste de la session. L'ordre qui fonctionne est donc le plus naturel — appuyez sur **Play**, puis mettez le casque pendant qu'AMS2 charge. La recherche dure environ deux minutes.

S'il n'apparaît toujours pas, **Settings** → **Support** → **View log** nomme la raison en toutes lettres, plutôt que de vous laisser deviner entre des causes qui se ressemblent toutes depuis l'intérieur d'un casque : le réglage du panneau était désactivé, il n'y a pas de SteamVR sur ce PC, le runtime est de ceux auxquels l'application ne peut pas s'accrocher, ou le panneau dessiné dans le jeu a pris le relais.

## Taille du panneau, distance et touche qui clique

Sous le réglage du panneau, **Panel size** (la taille) et **Distance** s'affichent en mètres avec un **−** et un **+**. Ils démarrent à 2,8 m de large et 1,50 m de distance, et les boutons se grisent aux extrémités : de 1,2 m à 5,0 m de large, de 0,75 m à 4,00 m de distance. Le casque sur la tête, vous voyez le panneau changer pendant que vous appuyez, car ces deux réglages-là s'appliquent tout de suite plutôt qu'au lancement suivant. Ils déplacent la version SteamVR du panneau ; sur celle que le mod dessine à l'intérieur du jeu, ils ne sont pas encore raccordés.

**VR confirm key** est la touche qui fait office de clic, que vous visiez du regard ou avec une manette. Elle démarre sur **M**. Appuyez sur **Change**, le bouton devient **Press a key…**, et la prochaine touche que vous enfoncez devient la vôtre. Prenez-en une dont Automobilista 2 se sert aussi — Entrée, Espace, Échap, Retour arrière — et un avertissement apparaît à côté : **{key} also confirms in AMS2. Pressing it will probably do something besides the click.** Rien n'est bloqué, mais un appui fait alors deux choses à la fois, et l'on se retrouve dans les Options du jeu sans comprendre pourquoi. Celui-là prend effet au prochain lancement du jeu.

## Quand le panneau apparaît, et quand il n'apparaîtra pas

Vous n'avez pas à le gérer. Il se déploie tant que vous êtes dans les menus du jeu et se rétracte quand vous roulez.

Tant que vous êtes réellement en piste, il n'apparaît jamais, et rien ne le fait revenir — ni la touche, ni la manette. C'est une règle ferme et non un oubli : un écran suspendu devant vous à 200 km/h n'est pas une fonctionnalité.

Il existe un cas intermédiaire. Une fois qu'un de nos week-ends de course est ouvert — vous êtes au garage, aux stands, en train de lire les temps des qualifications — ce sont bien les menus du jeu, mais le panneau reste volontairement à l'écart, parce qu'en jeu à plat l'application est réduite pendant tout ce passage aussi. **Insert** le fait sortir et le remasque, et sur le panneau SteamVR le bouton menu de votre manette fait la même chose. Voyez cela comme l'Alt+Tab du casque : cela marche dans les menus, cela ne prime jamais sur la règle de la piste, et la main est rendue à l'automatisme dès que vous changez de contexte.

Après la course, le panneau revient de lui-même avec votre résultat. Vous n'avez pas à l'appeler.

Il s'en va aussi pour de bon si vous fermez l'application, car ce que vous regardez est une copie vivante de la fenêtre de l'application. Il n'y a plus rien à copier une fois l'application partie : le panneau est retiré plutôt que laissé au-dessus de votre jeu comme une photographie figée.

Le fait d'être une copie de cette fenêtre veut dire que la barre du haut vient avec, et une étiquette là-haut mérite d'être lue attentivement. Sous votre nom, le coin affiche **REP** suivi d'un nombre à quatre chiffres. **Ce nombre est votre Rating, pas vos points de réputation.** L'étiquette est au mauvais endroit et elle sera corrigée ; d'ici là, lisez ce coin comme votre Rating. Vos points de réputation sont le nombre à deux ou trois chiffres affiché dans **Market** (l'onglet du marché des pilotes), sous **REPUTATION**.

## Pointer, cliquer, taper

Deux façons de viser, et vous ne choisissez pas entre elles. Bougez une manette et son laser prend la main, SteamVR dessinant le rayon et son point pour vous. Laissez les manettes tranquilles un instant — ce qui arrive dès que vous avez les deux mains sur un volant — et la visée passe au regard : un anneau blanc marque l'endroit que vous fixez, et il se remplit à l'instant où la touche de validation est enregistrée, ce qui vous permet de distinguer un clic parti d'un clic perdu.

Dans les deux cas, c'est la touche de validation qui clique. La gâchette seule ne suffit pas sur le panneau SteamVR, parce que le jeu y garde le focus des entrées ; la touche, elle, fonctionne sur les deux, et c'est pour cela qu'il n'y a qu'un seul geste à apprendre.

Les écrans longs défilent de deux façons. Le stick d'une manette fait défiler la liste que vous pointez, et deux flèches se tiennent contre le bord droit de l'application : elles n'apparaissent que s'il y a de quoi défiler et s'éteignent à chaque extrémité. Les listes déroulantes — les champs de date quand vous créez un pilote, par exemple — s'ouvrent à l'intérieur de la fenêtre avec de grandes lignes, pour qu'on puisse les atteindre au laser.

Cliquez dans un champ de texte et un **On-screen keyboard** (clavier à l'écran) s'ouvre en bas : lettres, chiffres, **⇧** pour une majuscule, **⌫**, plus **space**, **clear** et **done**. Le champ dans lequel vous tapez est encadré en couleur, car avec l'application en arrière-plan aucun curseur clignotant ne vous dit où partent les lettres. Il n'y a ni Ñ ni accents, exprès — moins de touches, c'est moins d'endroits où rater sa visée. Servez-vous-en pour votre nom de pilote, votre nom d'équipe, un nom de profil ou la recherche de livrées.

## Lancer une course avec le casque sur la tête

L'ordre est toujours le même, et le connaître est ce qui vous évite de toucher à ce qu'il ne faut pas.

D'abord l'avertissement ambre **Hands off for a few seconds** : *We're about to walk through Automobilista 2's menus and write your race into Custom Race. The game can't tell our clicks from yours while that happens, so give us a few seconds.* En VR, il énumère trois consignes au lieu de deux — *Don't touch the mouse, keyboard or wheel until you see ALL SET on screen*, *Don't Alt+Tab by hand either*, et celle qui ne vaut que dans un casque : *In the headset, try not to rest your eyes on one spot: Automobilista 2 fires the pointer where you look if you hold still long enough, and that counts as a click on whatever is under it.* Autrement dit : ne touchez à rien tant que **ALL SET** n'est pas à l'écran, ne basculez pas de fenêtre à la main, et gardez les yeux en mouvement, parce que le jeu déclenche son pointeur là où vous fixez.

Cet écran ne bloque rien. Il décompte sur son propre bouton — **Continue · 5** — et se libère tout seul, que vous appuyiez ou non. **Don't show this again** le masque définitivement, et **Settings** → **App preferences** → **Pre-race reminder** le fait revenir.

Ensuite le panneau devient opaque avec **Setting up your race…**, un indicateur d'activité, la ligne *Don't change the settings we've configured for this race.*, et la liste complète de ce qui est en train d'être écrit : **RACE**, **RIVALS**, **AI DIFFICULTY**, **WEATHER**, **START TIME**, **START**, **PIT RULES**, **PRACTICE / QUALI**, **CAR** et **TRACK**. Tout ce que le mod n'impose pas affiche **Not forced**, tout ce que vous avez décidé dans **Settings** affiche **Your setup**. En jeu à plat, la fenêtre du jeu est recouverte par ce même écran ; dans un casque, ce voile ne vous parvient jamais, alors c'est le panneau qui fait le voile.

Puis le verdict, sous une des trois formes :

- **ALL SET** — *Your race is configured. Some of it will not show here until the race loads, so do not worry if something looks wrong: leave it and hit Start.*
- **CHECK THE SETUP** — *We could not apply everything. Check this before hitting Start:*, suivi des groupes qui ne sont pas passés. **CAR** ou **TRACK** dans cette liste signifie que la course en préparation n'est pas celle qu'annonce votre calendrier, et il vaut mieux ressortir.
- **SHARED MEMORY OFF** — *This race will NOT be scored: the mod cannot see it start or finish.*, avec la solution en dessous : *AMS2 > Options > System > Shared Memory = "Project CARS 2", then restart the game*. Celui-là l'emporte sur les deux autres, parce qu'il rend la course entière inutile.

Quelques secondes plus tard, le panneau s'efface de lui-même et vous laisse devant Automobilista 2, avec **Race launched** — *Drive in Automobilista 2. This panel steps aside now and comes back on its own with your result once the race settles.* — puis **Waiting for the race to finish…** et un bouton **Back** si vous changez d'avis avant de rouler. Prenez **Back** et le panneau se remet à décider tout seul.

Si la préparation n'est jamais confirmée — tentative abandonnée, ou jeu qui n'a jamais répondu — le panneau s'efface quand même au bout d'une quarantaine de secondes, plutôt que de rester posé sur le bouton **Start**, hors de votre portée.

## Pourquoi l'application cesse de passer au premier plan

**Auto-switch focus** met normalement Automobilista 2 devant quand une course démarre et ramène l'application quand elle se termine. Avec le panneau dans le casque activé, c'est délibérément suspendu : retirer le focus au jeu en VR peut bloquer son chargement, et vous avez le panneau devant vous de toute façon, donc il n'y a rien vers quoi basculer. Le panneau remplace la bascule.

Donc si vous êtes en VR, que le panneau est activé et que vous vous surprenez à faire des Alt+Tab sur le bureau, la solution est d'en choisir un des deux :

- Servez-vous du panneau. **Insert** le déploie et le masque dans les menus, et il revient tout seul avec votre résultat. Vous ne devriez pas avoir besoin du bureau.
- Ou réglez **VR overlay panel** sur **Off**. Désactivé, un lancement VR se comporte exactement comme un lancement à plat : l'application passe devant quand le jeu atteint son menu, dans le mode de fenêtre où vous l'aviez laissée, et s'efface quand une course démarre. Cela suppose **Settings** → **App preferences** → **Auto-switch focus** sur **Automatic**, ce qui est sa valeur de départ.

Il n'y a que ces deux états. Aucune combinaison ne permet d'avoir à la fois le panneau activé et la fenêtre du bureau qui joue aux chaises musicales.

## Démarrer le jeu en VR sans l'application

Pas pour une carrière. Le fichier de surcouche du mod n'est dans votre dossier de jeu que tant que l'application est ouverte, et Automobilista 2 le lit à son démarrage — lancer le jeu depuis Steam, depuis un raccourci ou depuis le dossier du jeu vous donne donc un AMS2 ordinaire en VR : pas de carrière, pas de grilles à vous, aucun résultat enregistré. Aucun réglage n'y change rien, et il n'y a aucun moyen de se raccrocher après coup.

Ce que vous pouvez choisir, c'est la façon dont il démarre. **Choose in Steam** vous rend la fenêtre de lancement de Steam, de sorte que vous choisissez vous-même le point d'entrée pendant que l'application pose quand même son fichier au préalable et se raccroche ensuite. C'est la manière prise en charge d'atteindre le mode OpenXR d'AMS2.

## Si quelque chose cloche

- **« L'application dit Connected mais rien n'apparaît dans le casque »** — **Connected** parle de l'application et du jeu qui se sont trouvés ; cela ne dit rien du panneau. Appuyez sur **Play** et mettez le casque pendant qu'AMS2 charge, puisque le panneau monte avec le jeu et cherche pendant environ deux minutes. S'il n'apparaît jamais, **Settings** → **Support** → **View log** nomme la raison.
- **« J'ai activé VR overlay panel et le jeu s'est quand même lancé à plat »** — ce réglage ne lance jamais rien. **Game launch mode** doit être sur **VR**.
- **« J'ai activé le panneau avec le jeu déjà lancé et rien ne s'est passé »** — il est lu au lancement. La **VR confirm key** aussi. Relancez depuis **Play**.
- **« J'ai choisi Oculus VR mais ça a l'air de passer par SteamVR »** — l'option dit à Steam comment démarrer le jeu ; le chemin de rendu final dépend aussi de la façon dont votre casque est relié. Les deux chemins sont couverts, le panneau fonctionne dans les deux cas.
- **« Le panneau a disparu et Insert ne fait rien »** — si vous êtes en piste, c'est la règle et rien ne prime dessus. Dans les menus d'un week-end de course encore ouvert, appuyez de nouveau sur **Insert**, ou sur le bouton menu de votre manette ; si aucun des deux ne fait rien, le réglage du panneau était désactivé pour ce lancement.
- **« Panel size et Distance ne font rien »** — ils déplacent le panneau SteamVR. Sur le panneau que le mod dessine à l'intérieur du jeu, ils ne sont pas encore raccordés.
- **« Le panneau affiche une image fixe et les clics arrivent avec un temps de retard »** — c'est l'image qui a vieilli, pas le pointeur qui se comporte mal. Vérifiez que l'application est toujours ouverte et non réduite, puis relancez depuis **Play** ; si cela se reproduit, signalez-le avec le journal joint.
- **« Je clique dans un champ de texte et aucun clavier n'apparaît »** — le clavier à l'écran n'est armé que pour les lancements **SteamVR** et **Oculus VR**, pas pour **Choose in Steam**. Regardez lequel est sélectionné sur l'écran **Play**.
- **« Appuyer sur ma touche de validation ouvre quelque chose dans AMS2 »** — vous avez choisi une touche dont le jeu se sert aussi, et l'avertissement en dessous le dit nommément. Appuyez sur **Change**, prenez une lettre, puis relancez.
- **« Je clique sur des choses par accident, rien qu'en les regardant »** — c'est le pointeur au regard d'Automobilista 2, pas le nôtre : fixez assez longtemps un de ses boutons et il se déclenche. C'est pour cela que l'avertissement vous demande de garder les yeux en mouvement pendant l'écriture de la course.
- **« Je suis coincé sur l'écran d'avertissement »** — c'est un décompte, pas une barrière. Il se libère tout seul après quelques secondes et **Continue** le saute. Si ce sur quoi vous êtes coincé affiche plutôt **Setting up your race…**, c'est l'écran suivant et il se termine par un verdict ; si la préparation n'est jamais confirmée, le panneau s'efface quand même après une quarantaine de secondes et vous laisse devant le jeu.
- **« Le panneau me prévient que Shared Memory est désactivé »** — la course ne sera pas arbitrée du tout. Corrigez avant d'appuyer sur Start : **AMS2 > Options > System > Shared Memory = "Project CARS 2"**, puis relancez le jeu.
- **« L'application ne passe jamais devant en VR et je n'arrête pas de faire Alt+Tab »** — c'est volontaire tant que le panneau du casque est activé. Servez-vous du panneau, ou réglez **VR overlay panel** sur **Off** pour retrouver le comportement à plat.
- **« J'ai lancé depuis Steam en VR et l'application ne s'est jamais raccrochée »** — c'est à l'application de lancer le jeu. Passez par **Play**, et par **Choose in Steam** s'il vous faut choisir vous-même le point d'entrée.
- **« Le coin du panneau dit REP et ce nombre ressemble à mon rating »** — c'est votre Rating. L'étiquette est fausse et sera corrigée. Vos points de réputation sont dans **Market**, sous **REPUTATION**.

## Voir aussi

- [Dépannage de la VR](FR-VR-Troubleshooting)
- [Naviguer sans souris](FR-Navigating-Without-A-Mouse)
- [Se raccrocher à AMS2](FR-Linking-With-AMS2)
- [Réglages AMS2 obligatoires](FR-Required-AMS2-Settings)
- [**Settings**](FR-Settings)
- [Votre première course, du début à la fin](FR-Your-First-Race-Start-To-Finish)
- [Glossaire](FR-Glossary)
- [Dépannage](FR-Troubleshooting)

---

[English](Playing-In-VR) · [Español](ES-Playing-In-VR) · [Português](PT-Playing-In-VR) · [Italiano](IT-Playing-In-VR) · [Deutsch](DE-Playing-In-VR) · **Français** · [Русский](RU-Playing-In-VR) · [한국어](KO-Playing-In-VR)

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
