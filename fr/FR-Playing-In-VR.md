# Jouer en VR

La même carrière, vécue depuis le casque : l'application est dessinée en panneau flottant devant vous, vous cliquez dessus du regard ou en pointant, et il s'efface quand vous roulez.

## Le réglage qui vous met en VR n'est pas celui qui s'appelle VR overlay panel

Ces deux-là sont confondus en permanence, alors autant commencer par là.

**Mode de lancement du jeu** (le mode de lancement du jeu) est celui qui vous met en VR. Réglez-le sur **VR** et **Jouer** démarre Automobilista 2 en réalité virtuelle. Laissé sur **Écran plat**, le jeu s'ouvre sur votre écran, quoi que vous changiez ailleurs.

**Panneau overlay VR** (le panneau flottant de l'application dans le casque) ne décide que d'une chose : que l'application soit dessinée ou non à l'intérieur du casque. Désactivez-le et le jeu tourne toujours en VR, exactement comme avant — l'application reste simplement sur votre écran et vous relevez le casque pour vous en servir. Votre carrière, vos grilles et vos résultats sont identiques dans les deux cas. Le réglage se décrit lui-même : *Affiche un panneau flottant avec l'app dans le casque quand tu joues en VR, avec un pointeur pour cliquer dessus. Fonctionne pareil sur SteamVR et sur Oculus. Il se déploie dans les menus et se rétracte pendant que tu conduis. Prend effet au prochain lancement du jeu.*

Les deux vivent sur l'écran **Jouer**, sous le bouton. La ligne **Mode de lancement du jeu** propose **Écran plat** et **VR** ; appuyer sur **VR** déplie en dessous un bloc avec le runtime, le réglage du panneau, sa taille, sa distance et sa touche de validation. **Réglages** → **Préférences de l'app** a aussi une ligne **Mode de lancement du jeu**, mais ce sont là quatre boutons à plat — **Écran plat**, **SteamVR**, **Oculus VR**, **Choisir dans Steam** — et rien sur le panneau. Le panneau et ses réglages n'existent qu'à côté de **Jouer**.

## Choisir un runtime

Avec **VR** sélectionné, **Runtime VR** en propose trois, chacun avec sa ligne :

| Option | Ce que l'application en dit |
|---|---|
| **SteamVR** | **Any headset — recommended**, marqué **Expérimental** |
| **Oculus VR** | **Meta/Oculus natif (Link) — latence plus faible**, marqué **Expérimental** |
| **Choisir dans Steam** | **Opens Steam's launch picker — OpenXR, motion rigs, OpenComposite** |

Si vous jouez via OpenComposite (avec le VDXR de Virtual Desktop, PimaxXR, WMR ou l'OpenXR de Meta), le mod le détecte tout seul : choisissez **SteamVR** ou **Oculus VR** comme d'habitude, le jeu démarre directement dans OpenComposite, et le panneau est dans votre casque.

Ce choix dit à Steam comment démarrer le jeu. Il ne décide pas entièrement du chemin par lequel le jeu rend ensuite l'image : sur un Quest, une session câblée et une session sans fil peuvent aboutir à deux chemins différents depuis la même option. Ce n'est pas grave. Il existe deux versions du panneau dans le casque, une par chemin, et l'application passe la main à celle que votre session utilise réellement. De l'intérieur du casque, vous ne pouvez pas les distinguer, et vous n'êtes pas censé avoir à le faire.

**Choisir dans Steam** est l'exception qu'il faut connaître. Elle confie la décision à la fenêtre de lancement de Steam, qui est la seule voie vers l'entrée OpenXR d'AMS2 — celle dont ont besoin les outils de compensation pour cockpits dynamiques. Comme l'application ne peut pas savoir ce que vous avez cliqué dans cette fenêtre, elle n'arme rien dans le casque pour ce mode : ni panneau, ni clavier à l'écran, ni écran de lancement de course. Cela veut dire aussi que **Jouer** peut rester sur **AMS2 n'a pas démarré à temps.** pendant que le sélecteur de Steam attend une réponse que personne ne lui a donnée. Répondez au sélecteur et l'application se raccroche quand même.

## Être raccroché et avoir un panneau sont deux choses différentes

**Connecté**, sur l'écran **Jouer**, veut dire que l'application et le jeu se sont trouvés. Cela ne dit rien du casque : **Connecté** avec un casque vide n'est donc pas une contradiction.

Le panneau démarre quand vous appuyez sur **Jouer**, pas quand vous ouvrez l'application. C'est délibéré : une application ouverte avant que vous n'ayez mis le casque ne trouverait aucun casque, échouerait une fois, et vous laisserait sans rien pour le reste de la session. L'ordre qui fonctionne est donc le plus naturel — appuyez sur **Jouer**, puis mettez le casque pendant qu'AMS2 charge. La recherche dure environ deux minutes.

S'il n'apparaît toujours pas, **Réglages** → **Support** → **Voir le journal** nomme la raison en toutes lettres, plutôt que de vous laisser deviner entre des causes qui se ressemblent toutes depuis l'intérieur d'un casque : le réglage du panneau était désactivé, il n'y a pas de SteamVR sur ce PC, le runtime est de ceux auxquels l'application ne peut pas s'accrocher, ou le panneau dessiné dans le jeu a pris le relais.

## Taille du panneau, distance et touche qui clique

Sous le réglage du panneau, **Taille du panneau** (la taille) et **Distance** s'affichent en mètres avec un **−** et un **+**. Ils démarrent à 2,8 m de large et 1,50 m de distance, et les boutons se grisent aux extrémités : de 1,2 m à 5,0 m de large, de 0,75 m à 4,00 m de distance. Le casque sur la tête, vous voyez le panneau changer pendant que vous appuyez, car ces deux réglages-là s'appliquent tout de suite plutôt qu'au lancement suivant. Ils déplacent la version SteamVR du panneau ; sur celle que le mod dessine à l'intérieur du jeu, ils ne sont pas encore raccordés.

La **Touche de validation VR** est la touche qui sert de clic, que vous visiez avec le regard ou avec une manette. Elle vaut **M** au départ. Vous pouvez aussi valider avec un bouton de votre volant, button box ou manette, qui fonctionne à côté de la touche. Appuyez sur **Changer**, le bouton devient **Appuie sur une touche…**, et la prochaine touche que vous pressez la remplace. Choisissez-en une qu'Automobilista 2 utilise aussi — Entrée, Espace, Échap, Retour arrière — et un avertissement apparaît à côté : **{key} confirme aussi dans AMS2. L'appuyer fera sans doute autre chose en plus du clic.** Rien n'est bloqué, mais une pression fait alors deux choses à la fois, et on se retrouve dans les Options du jeu à se demander pourquoi. Ce réglage prend effet au prochain lancement du jeu.

## Quand le panneau apparaît, et quand il n'apparaîtra pas

Vous n'avez pas à le gérer. Il se déploie tant que vous êtes dans les menus du jeu et se rétracte quand vous roulez.

Tant que vous êtes réellement en piste, il n'apparaît jamais, et rien ne le fait revenir — ni la touche, ni la manette. C'est une règle ferme et non un oubli : un écran suspendu devant vous à 200 km/h n'est pas une fonctionnalité.

Il existe un cas intermédiaire. Une fois qu'un de nos week-ends de course est ouvert — vous êtes au garage, aux stands, en train de lire les temps des qualifications — ce sont bien les menus du jeu, mais le panneau reste volontairement à l'écart, parce qu'en jeu à plat l'application est réduite pendant tout ce passage aussi. **Insert** le fait sortir et le remasque, et sur le panneau SteamVR le bouton menu de votre manette fait la même chose. Voyez cela comme l'Alt+Tab du casque : cela marche dans les menus, cela ne prime jamais sur la règle de la piste, et la main est rendue à l'automatisme dès que vous changez de contexte.

Après la course, le panneau revient de lui-même avec votre résultat. Vous n'avez pas à l'appeler.

Il s'en va aussi pour de bon si vous fermez l'application, car ce que vous regardez est une copie vivante de la fenêtre de l'application. Il n'y a plus rien à copier une fois l'application partie : le panneau est retiré plutôt que laissé au-dessus de votre jeu comme une photographie figée.

Comme c'est une copie de cette fenêtre, la barre supérieure vient avec. Sous votre nom, le coin affiche **COTE** avec un nombre à quatre chiffres, qui est votre Rating. Les points de réputation sont un nombre à part, affiché comme **REP** dans **Résultats**.

## Pointer, cliquer, taper

Deux façons de viser, et vous ne choisissez pas entre elles. Bougez une manette et son laser prend la main, SteamVR dessinant le rayon et son point pour vous. Laissez les manettes tranquilles un instant — ce qui arrive dès que vous avez les deux mains sur un volant — et la visée passe au regard : un anneau blanc marque l'endroit que vous fixez, et il se remplit à l'instant où la touche de validation est enregistrée, ce qui vous permet de distinguer un clic parti d'un clic perdu.

Dans les deux cas, c'est la touche de validation qui clique. La gâchette seule ne suffit pas sur le panneau SteamVR, parce que le jeu y garde le focus des entrées ; la touche, elle, fonctionne sur les deux, et c'est pour cela qu'il n'y a qu'un seul geste à apprendre.

Les longs écrans défilent de trois façons. Le stick d'une manette fait défiler la liste que vous pointez ; on peut saisir la barre de défilement elle-même — pointez-la, maintenez le clic et bougez ; et deux flèches sont posées contre le bord droit de l'app, n'apparaissant que lorsqu'il y a quelque chose à faire défiler et s'estompant à chaque extrémité. En mode regard, vous pouvez faire défiler en regardant l'une d'elles. Les listes déroulantes — les champs de date à la création d'un pilote, par exemple — s'ouvrent dans la fenêtre avec de grandes lignes, pour qu'un laser puisse les atteindre.

Cliquez dans un champ de texte et un **Clavier à l'écran** (clavier à l'écran) s'ouvre en bas : lettres, chiffres, **⇧** pour une majuscule, **⌫**, plus **espace**, **effacer** et **terminé**. Le champ dans lequel vous tapez est encadré en couleur, car avec l'application en arrière-plan aucun curseur clignotant ne vous dit où partent les lettres. Il n'y a ni Ñ ni accents, exprès — moins de touches, c'est moins d'endroits où rater sa visée. Servez-vous-en pour votre nom de pilote, votre nom d'équipe, un nom de profil ou la recherche de livrées.

## Lancer une course avec le casque sur la tête

L'ordre est toujours le même, et le connaître est ce qui vous évite de toucher à ce qu'il ne faut pas.

D'abord l'avertissement ambre **Ne touche à rien quelques secondes** : *On va parcourir les menus d'Automobilista 2 et écrire ta course dans Custom Race. Le jeu ne peut pas distinguer nos clics des tiens pendant ce temps, alors laisse-nous quelques secondes.* En VR, il énumère trois consignes au lieu de deux — *Don't touch the mouse, keyboard or wheel until you see ALL SET on screen*, *Don't Alt+Tab by hand either*, et celle qui ne vaut que dans un casque : *Dans le casque, évite de fixer un point trop longtemps : Automobilista 2 envoie le pointeur là où tu regardes si tu restes immobile assez longtemps, et ça compte comme un clic sur ce qu'il y a en dessous.* Autrement dit : ne touchez à rien tant qu'**ALL SET** n'est pas à l'écran, ne basculez pas de fenêtre à la main, et gardez les yeux en mouvement, parce que le jeu déclenche son pointeur là où vous fixez.

Cet écran ne bloque rien. Il décompte sur son propre bouton — **Continue · 5** — et se libère tout seul, que vous appuyiez ou non. **Ne plus afficher** le masque définitivement, et **Réglages** → **Préférences de l'app** → **Rappel avant la course** le fait revenir.

Ensuite le panneau devient opaque avec **Setting up your race…**, un indicateur d'activité, la ligne *Don't change the settings we've configured for this race.*, et la liste complète de ce qui est en train d'être écrit : **Course**, **RIVALS**, **AI DIFFICULTY**, **WEATHER**, **START TIME**, **START**, **PIT RULES**, **PRACTICE / QUALI**, **CAR** et **TRACK**. Tout ce que le mod n'impose pas affiche **Non forcé**, tout ce que vous avez décidé dans **Réglages** affiche **Your setup**. En jeu à plat, la fenêtre du jeu est recouverte par ce même écran ; dans un casque, ce voile ne vous parvient jamais, alors c'est le panneau qui fait le voile.

Puis le verdict, sous une des trois formes :

- **ALL SET** — *Your race is configured. Some of it will not show here until the race loads, so do not worry if something looks wrong: leave it and hit Start.*
- **CHECK THE SETUP** — *We could not apply everything. Check this before hitting Start:*, suivi des groupes qui ne sont pas passés. **CAR** ou **TRACK** dans cette liste signifie que la course en préparation n'est pas celle qu'annonce votre calendrier, et il vaut mieux ressortir.
- **SHARED MEMORY OFF** — *This race will NOT be scored: the mod cannot see it start or finish.*, avec la solution en dessous : *AMS2 > Options > System > Shared Memory = "Project CARS 2", then restart the game*. Celui-là l'emporte sur les deux autres, parce qu'il rend la course entière inutile.

Quelques secondes plus tard, le panneau s'efface de lui-même et vous laisse devant Automobilista 2, avec **Course lancée** — *Roule dans Automobilista 2. Ce panneau s'efface et revient tout seul avec ton résultat une fois la course réglée.* — puis **En attente de la fin de la course…** et un bouton **Précédent** si vous changez d'avis avant de rouler. Prenez **Précédent** et le panneau se remet à décider tout seul.

Si la préparation n'est jamais confirmée — tentative abandonnée, ou jeu qui n'a jamais répondu — le panneau s'efface quand même au bout d'une quarantaine de secondes, plutôt que de rester posé sur le bouton **Start**, hors de votre portée.

## Pourquoi l'application cesse de passer au premier plan

**Changement de focus auto** met normalement Automobilista 2 devant quand une course démarre et ramène l'application quand elle se termine. Avec le panneau dans le casque activé, c'est délibérément suspendu : retirer le focus au jeu en VR peut bloquer son chargement, et vous avez le panneau devant vous de toute façon, donc il n'y a rien vers quoi basculer. Le panneau remplace la bascule.

Donc si vous êtes en VR, que le panneau est activé et que vous vous surprenez à faire des Alt+Tab sur le bureau, la solution est d'en choisir un des deux :

- Servez-vous du panneau. **Insert** le déploie et le masque dans les menus, et il revient tout seul avec votre résultat. Vous ne devriez pas avoir besoin du bureau.
- Ou réglez **Panneau overlay VR** sur **Non**. Désactivé, un lancement VR se comporte exactement comme un lancement à plat : l'application passe devant quand le jeu atteint son menu, dans le mode de fenêtre où vous l'aviez laissée, et s'efface quand une course démarre. Cela suppose **Réglages** → **Préférences de l'app** → **Changement de focus auto** sur **Automatique**, ce qui est sa valeur de départ.

Il n'y a que ces deux états. Aucune combinaison ne permet d'avoir à la fois le panneau activé et la fenêtre du bureau qui joue aux chaises musicales.

## Démarrer le jeu en VR sans l'application

Pas pour une carrière. Le fichier de surcouche du mod n'est dans votre dossier de jeu que tant que l'application est ouverte, et Automobilista 2 le lit à son démarrage — lancer le jeu depuis Steam, depuis un raccourci ou depuis le dossier du jeu vous donne donc un AMS2 ordinaire en VR : pas de carrière, pas de grilles à vous, aucun résultat enregistré. Aucun réglage n'y change rien, et il n'y a aucun moyen de se raccrocher après coup.

Ce que vous pouvez choisir, c'est la façon dont il démarre. **Choisir dans Steam** vous rend la fenêtre de lancement de Steam, de sorte que vous choisissez vous-même le point d'entrée pendant que l'application pose quand même son fichier au préalable et se raccroche ensuite. C'est la manière prise en charge d'atteindre le mode OpenXR d'AMS2.

## Si quelque chose cloche

- **« L'application dit Connected mais rien n'apparaît dans le casque »** — **Connecté** parle de l'application et du jeu qui se sont trouvés ; cela ne dit rien du panneau. Appuyez sur **Jouer** et mettez le casque pendant qu'AMS2 charge, puisque le panneau monte avec le jeu et cherche pendant environ deux minutes. S'il n'apparaît jamais, **Réglages** → **Support** → **Voir le journal** nomme la raison.
- **« J'ai activé VR overlay panel et le jeu s'est quand même lancé à plat »** — ce réglage ne lance jamais rien. **Mode de lancement du jeu** doit être sur **VR**.
- **« J'ai activé le panneau avec le jeu déjà lancé et rien ne s'est passé »** — il est lu au lancement. La **Touche de validation VR** aussi. Relancez depuis **Jouer**.
- **« J'ai choisi Oculus VR mais ça a l'air de passer par SteamVR »** — l'option dit à Steam comment démarrer le jeu ; le chemin de rendu final dépend aussi de la façon dont votre casque est relié. Les deux chemins sont couverts, le panneau fonctionne dans les deux cas.
- **« Le panneau a disparu et Insert ne fait rien »** — si vous êtes en piste, c'est la règle et rien ne prime dessus. Dans les menus d'un week-end de course encore ouvert, appuyez de nouveau sur **Insert**, ou sur le bouton menu de votre manette ; si aucun des deux ne fait rien, le réglage du panneau était désactivé pour ce lancement.
- **« Panel size et Distance ne font rien »** — ils déplacent le panneau SteamVR. Sur le panneau que le mod dessine à l'intérieur du jeu, ils ne sont pas encore raccordés.
- **« Le panneau affiche une image fixe et les clics arrivent avec un temps de retard »** — c'est l'image qui a vieilli, pas le pointeur qui se comporte mal. Vérifiez que l'application est toujours ouverte et non réduite, puis relancez depuis **Jouer** ; si cela se reproduit, signalez-le avec le journal joint.
- **« Je clique dans un champ de texte et aucun clavier n'apparaît »** — le clavier à l'écran n'est armé que pour les lancements **SteamVR** et **Oculus VR**, pas pour **Choisir dans Steam**. Regardez lequel est sélectionné sur l'écran **Jouer**.
- **« Appuyer sur ma touche de validation ouvre quelque chose dans AMS2 »** — vous avez choisi une touche dont le jeu se sert aussi, et l'avertissement en dessous le dit nommément. Appuyez sur **Changer**, prenez une lettre, puis relancez.
- **« Je clique sans cesse par accident rien qu'en regardant »** - c'est le pointeur au regard d'Automobilista 2. **Clic au regard d’AMS2**, à côté des réglages VR, décide s'il le fait : il est désactivé par défaut et appliqué au lancement du jeu.
- **« Je suis coincé sur l'écran d'avertissement »** — c'est un décompte, pas une barrière. Il se libère tout seul après quelques secondes et **Continuer** le saute. Si ce sur quoi vous êtes coincé affiche plutôt **Setting up your race…**, c'est l'écran suivant et il se termine par un verdict ; si la préparation n'est jamais confirmée, le panneau s'efface quand même après une quarantaine de secondes et vous laisse devant le jeu.
- **« Le panneau me prévient que Shared Memory est désactivé »** — la course ne sera pas arbitrée du tout. Corrigez avant d'appuyer sur Start : **AMS2 > Options > System > Shared Memory = "Project CARS 2"**, puis relancez le jeu.
- **« L'application ne passe jamais devant en VR et je n'arrête pas de faire Alt+Tab »** — c'est volontaire tant que le panneau du casque est activé. Servez-vous du panneau, ou réglez **Panneau overlay VR** sur **Non** pour retrouver le comportement à plat.
- **« J'ai lancé depuis Steam en VR et l'application ne s'est jamais raccrochée »** — c'est à l'application de lancer le jeu. Passez par **Jouer**, et par **Choisir dans Steam** s'il vous faut choisir vous-même le point d'entrée.
## Voir aussi

- [Dépannage de la VR](FR-VR-Troubleshooting)
- [Naviguer sans souris](FR-Navigating-Without-A-Mouse)
- [Se raccrocher à AMS2](FR-Linking-With-AMS2)
- [Réglages AMS2 obligatoires](FR-Required-AMS2-Settings)
- [Réglages](FR-Settings)
- [Votre première course, du début à la fin](FR-Your-First-Race-Start-To-Finish)
- [Glossaire](FR-Glossary)
- [Dépannage](FR-Troubleshooting)

---

[English](Playing-In-VR) · [Español](ES-Playing-In-VR) · [Português](PT-Playing-In-VR) · [Italiano](IT-Playing-In-VR) · [Deutsch](DE-Playing-In-VR) · **Français** · [Русский](RU-Playing-In-VR) · [한국어](KO-Playing-In-VR)

_Zero to Apex 0.8.3 - page reviewed 2026-12-22._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
