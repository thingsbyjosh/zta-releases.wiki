# Dépannage de la VR

Quoi vérifier quand le casque reste vide, quand une course sort à moitié écrite, ou quand vos outils de cockpit dynamique cessent de fonctionner dès que vous lancez depuis l'application.

## Connected dans l'application, rien dans le casque

**Connecté**, sur l'écran **Jouer**, ne veut dire qu'une chose : l'application et le jeu se sont trouvés. Le panneau à l'intérieur du casque est une mécanique à part, avec son propre réglage, ses propres conditions et ses propres façons de tomber en panne. **Connecté** avec un casque vide n'est pas une contradiction. Cela veut dire que la moitié qui porte votre carrière fonctionne et que celle qui la dessine devant vous, non.

Laissez un moment à la liaison avant de supposer quoi que ce soit. En VR, le moteur met environ quinze secondes de plus à répondre qu'en lancement sur écran plat, parce que le jeu charge encore pendant que l'app interroge. Pendant ce laps, vous pouvez voir **AMS2 est lancé mais pas relié à l'app. Appuie sur Redémarrer AMS2 pour le relier.** et cela ne veut rien dire du tout. Ça se règle tout seul.

Ensuite, descendez cette liste. Les deux premiers points expliquent l'essentiel des cas.

**Appuyez d'abord sur Play, mettez le casque ensuite.** Le panneau démarre quand vous appuyez sur **Jouer**, pas quand vous ouvrez l'application. Cet ordre est délibéré : une application ouverte avant que le casque ne soit sur la tête ne trouve aucun casque, échoue une fois, et vous laisserait sans rien pour le reste de la session. Adossé à **Jouer**, l'ordre naturel devient le bon — appuyez, puis mettez le casque pendant qu'Automobilista 2 charge. L'application cherche pendant environ deux minutes après l'appui.

**Le réglage est lu au lancement.** À côté de **Jouer**, **Mode de lancement du jeu** doit être sur **VR**, ce qui déplie le bloc d'options en dessous, et **Panneau overlay VR** dans ce bloc doit afficher **Oui**. Sa propre description se termine par la partie que tout le monde saute : *It deploys in the menus and retracts while you drive. Takes effect the next time you launch the game.* L'activer avec le jeu déjà lancé ne change rien avant le lancement suivant. Il en va de même pour **Touche de validation VR**.

**Choose in Steam n'arme rien dans le casque.** Des trois entrées de **Runtime VR**, seules **SteamVR** et **Oculus VR** mettent quelque chose dans votre casque. **Choisir dans Steam** confie la décision à la fenêtre de lancement de Steam, et comme l'application ne peut pas savoir quelle entrée vous y avez choisie, elle n'arme aucune des mécaniques du casque : ni panneau, ni clavier à l'écran, ni écran de préparation de course. C'est le mode des cockpits dynamiques, et il a sa propre section plus bas.

**Laissez l'application ouverte et non réduite.** Ce que vous voyez dans le casque est une copie vivante de la fenêtre de l'application. Fermez l'application avec le jeu en cours et le panneau est retiré volontairement, plutôt que laissé au-dessus de votre course comme une photographie figée.

**Puis lisez le journal.** **Réglages** → **Support** → **Voir le journal** porte une ligne pour chaque raison possible du non-démarrage du panneau : le réglage était désactivé dans vos préférences, il n'y a pas de runtime SteamVR sur ce PC, le runtime est de ceux auxquels l'application ne peut pas s'accrocher, ou le panneau dessiné dans le jeu a pris le relais. Quatre causes rigoureusement identiques vues de l'intérieur d'un casque, nommées une par une. Lisez-le avant de commencer à changer de runtime.

## Quest 3 : le bouton de runtime ne décide pas quel panneau vous obtenez

Il y a deux panneaux derrière ce réglage unique. L'un est dessiné via SteamVR par l'application. L'autre est dessiné par le mod à l'intérieur du jeu, et c'est celui que vous obtenez quand le jeu passe par la voie native Meta/Oculus. Vous ne choisissez pas entre eux, et de l'intérieur du casque ils se ressemblent : même réglage, même touche de validation, même image.

Lequel vous obtenez est décidé par ce que le jeu a réellement chargé, pas par le bouton que vous avez pressé. Sur un Quest 3, cela compte, parce que le même bouton mène dans les deux directions selon la façon dont le casque est relié : par Link, le jeu charge souvent la voie native, tandis que le même casque via Steam Link ou Virtual Desktop passe par SteamVR. L'application interroge donc le jeu plutôt que de se fier au bouton, et quand le panneau dans le jeu est vivant, celui de SteamVR s'éteint au lieu de lui disputer la même place.

Ce que le bouton de runtime décide vraiment, c'est la façon dont Steam démarre le jeu. **SteamVR**, avec la mention *Any headset — recommended*, demande à Steam l'entrée de lancement SteamVR du jeu. **Oculus VR**, avec la mention *Meta/Oculus natif (Link) — latence plus faible*, demande son entrée Oculus. Les deux portent l'étiquette **Expérimental**. Donc si le symptôme est que le jeu ne démarre pas du tout en VR — plutôt qu'un panneau absent dans une session VR qui fonctionne — c'est bien ce couple-là qu'il faut changer : relancez avec l'autre et voyez quelle entrée votre mode de transmission accepte.

Il existe un indice pour savoir sur quel panneau vous êtes tombé. Appuyez sur **−** et **+** de **Taille du panneau** ou de **Distance** avec le casque sur la tête. Si le panneau bouge sous vos yeux, vous êtes sur celui de SteamVR. Si rien ne se passe, vous êtes sur le panneau que le mod dessine à l'intérieur du jeu, où ces deux réglages ne sont pas encore raccordés. Le réglage d'activation et la **Touche de validation VR**, eux, fonctionnent sur les deux.

## OpenComposite

OpenComposite fonctionne, avec le panneau de l'app dans votre casque. Si vous jouez avec (VDXR de Virtual Desktop, PimaxXR, WMR ou l'OpenXR de Meta), le mod le détecte tout seul : choisissez **SteamVR** ou **Oculus VR** comme d'habitude et le jeu démarre directement dans OpenComposite sans ouvrir SteamVR. Dans les menus, l'app est un panneau devant vous, comme en mode Oculus : visez avec la tête et validez avec votre touche ou bouton.

La version 0.8.1 pouvait faire afficher à AMS2 une erreur OpenComposite et le fermer dès le chargement de la VR. La 0.8.2 l'a corrigé, mettez donc à jour si vous êtes en 0.8.1.

## Saccades via Virtual Desktop et SteamVR

La VR via Virtual Desktop et SteamVR peut saccader, avec ou sans le mod. Quest Link en mode **Oculus VR**, ou OpenComposite avec VDXR, qui évite SteamVR, tournent sans à-coups sur la machine où cela a été observé.

## Cockpits dynamiques et mode OpenXR d'AMS2

Les outils de compensation de mouvement s'accrochent au mode OpenXR du jeu. Ni **SteamVR** ni **Oculus VR** ne démarrent ce mode — ils demandent à Steam les entrées SteamVR et Oculus — et c'est pour cela qu'un cockpit qui compense parfaitement quand vous lancez Automobilista 2 depuis votre bibliothèque Steam devient inerte dès que vous le lancez depuis l'application. Rien n'est bloqué. Le jeu tourne simplement dans un autre mode que celui que vos outils surveillent.

La voie est **Runtime VR** → **Choisir dans Steam**, avec la mention *Opens Steam's launch picker — OpenXR, motion rigs, OpenComposite*. Appuyez sur **Jouer**, Steam vous montre la même fenêtre de lancement que depuis votre bibliothèque, vous choisissez l'entrée OpenXR, et votre cockpit fonctionne comme toujours. L'application pose quand même son fichier au préalable et se raccroche ensuite, le côté carrière n'est donc pas affecté.

Ce choix coûte deux choses. L'application n'arme rien dans votre casque, pour la raison ci-dessus. Et **Jouer** vous attend désormais : la fenêtre de Steam est ouverte, l'application compte, et si vous laissez le sélecteur sans réponse assez longtemps, vous obtenez **AMS2 n'a pas démarré à temps.** Ce message ne met pas fin à la tentative — répondez au sélecteur, et quand le jeu finit par démarrer, l'application se raccroche d'elle-même.

Il n'existe aucun moyen de démarrer le jeu vous-même et de vous raccrocher après coup, ni en VR ni à plat. C'est à l'application de le lancer.

## Une course qui sort à moitié écrite

C'est le cas qui ressemble à un mod défaillant et qui est presque toujours une histoire de fenêtre.

Votre course est écrite dans le **Custom Race** d'Automobilista 2 en parcourant les menus du jeu, et ces clics de synthèse ne sont émis que tant que la fenêtre de bureau du jeu est au premier plan. Le mod met cette fenêtre devant lui-même et attend environ cinq secondes que le focus se pose avant de continuer malgré tout. En VR, cette étape est fragile, parce que le miroir de bureau est la fenêtre que personne ne regarde : elle est derrière l'application, ou réduite, ou vous cliquez ailleurs pendant la préparation. Les clics qui atterrissent ailleurs sont perdus, et la course se construit à partir de ce que le menu affichait à ce moment-là.

**OpenXR aggrave la chose, et cela vaut la peine d'être compris.** Le réglage d'affichage que l'assistant de premier démarrage vérifie et corrige est celui que le jeu utilise pour sa fenêtre de bureau, et c'est le seul auquel l'application touche. Un lancement VR — **SteamVR**, **Oculus VR** ou OpenXR via le sélecteur — construit sa fenêtre à partir des réglages d'affichage VR du jeu, que l'application ne lit ni n'écrit. Un **Exigence d'affichage** au vert dans l'assistant ne promet donc rien sur la fenêtre que produit un lancement VR, et une fenêtre miroir jamais dessinée correctement est exactement la condition qui laisse les écritures à moitié abouties.

Vous pouvez voir le résultat avant de vous engager. Le panneau affiche **Setting up your race…** avec la liste de ce qui entre, puis un verdict :

- **ALL SET** — *Your race is configured. Some of it will not show here until the race loads, so do not worry if something looks wrong: leave it and hit Start.*
- **CHECK THE SETUP**, en ambre — *We could not apply everything. Check this before hitting Start:* — suivi des groupes qui ne sont pas passés, nommés comme la liste de préparation les nomme : **Course**, **RIVALS**, **AI DIFFICULTY**, **WEATHER**, **START TIME**, **START**, **PIT RULES**, **PRACTICE / QUALI**, **CAR**, **TRACK**.

**CAR** ou **TRACK** dans cette liste signifie que la course en construction n'est pas celle qu'annonce votre calendrier. Ressortez plutôt que de la démarrer.

Donc, avant d'appuyer sur **Course** : laissez la fenêtre de bureau d'Automobilista 2 visible et devant, puis n'y touchez plus. L'avertissement ambre qui s'affiche pendant l'opération énonce les deux consignes, et en VR il en ajoute une troisième : *Ne touche ni à la souris, ni au clavier, ni au volant tant que tu ne vois pas TOUT PRÊT à l'écran. Un clic de ta part tombe dans le même menu et annule ce qu'on vient d'écrire.*, *Ne fais pas non plus Alt+Tab toi-même. L'app s'efface toute seule et revient quand la course est finie.*, et *Dans le casque, évite de fixer un point trop longtemps : Automobilista 2 envoie le pointeur là où tu regardes si tu restes immobile assez longtemps, et ça compte comme un clic sur ce qu'il y a en dessous.*

Cette dernière consigne vise le pointeur au regard du jeu lui-même, un réglage de ses options VR et non quelque chose de notre fait, et c'est pour cela qu'une course peut être défaite par quelqu'un qui n'a touché à rien.

Si vous avez masqué l'avertissement avec **Ne plus afficher**, il revient depuis **Réglages** → **Préférences de l'app** → **Rappel avant la course**.

## Le pointeur qui s'échappe de la fenêtre du jeu

Le symptôme ne trompe pas : vous cliquez dans Automobilista 2, et quelques secondes plus tard le focus saute et votre pointeur est de nouveau hors de la fenêtre du jeu.

C'est le jeu qui ne tourne pas en fenêtre sans bordure. C'est une exigence de l'écran plat plutôt que de la VR — l'application recouvre la fenêtre du jeu en mode gestion et lui rend le focus quand une course démarre, et ni l'un ni l'autre ne fonctionne sur une fenêtre que le jeu possède en exclusivité. Les joueurs en VR y tombent tout de même plus souvent, pour la raison de la section précédente : la vérification de l'assistant n'a jamais regardé que le côté fenêtre de bureau, et un lancement VR ne lit pas ce réglage.

Cette vérification n'a lieu qu'une fois, dans l'assistant, et plus jamais ensuite. Repassez en plein écran des mois plus tard et rien ne vous le dira ; vous l'apprendrez par le pointeur. [Réglages AMS2 obligatoires](FR-Required-AMS2-Settings) traite le côté assistant, y compris **Corrige-le pour moi** et **Revérifier**.

## Shared Memory, lu depuis l'intérieur du casque

L'avertissement qui compte le plus en VR est celui qui rend la course entière inutile. Sur le panneau, en ambre, avant que vous n'appuyiez sur Start : **SHARED MEMORY OFF** — *This race will NOT be scored: the mod cannot see it start or finish.* — avec la solution en dessous : *AMS2 > Options > System > Shared Memory = "Project CARS 2", then restart the game*.

Il l'emporte sur **CHECK THE SETUP** sur cet écran, parce que c'est le seul qui ne se rattrape pas. Vous pouvez courir avec la mauvaise règle d'arrêt au stand et engranger quand même le résultat ; une course que le mod n'a jamais vue n'existe pas. Le redémarrage fait partie du réglage — le jeu n'ouvre ce canal qu'à son démarrage.

## Le panneau qui s'en va, et les cas où c'est normal

Trois des façons dont le panneau disparaît ne sont pas des pannes.

Il ne s'affiche jamais tant que vous roulez, et rien ne prime là-dessus — ni la touche de validation, ni la manette. Une fois votre course lancée et jusqu'à votre retour au menu principal du jeu, la règle automatique le maintient rétracté, y compris dans les menus internes du jeu pendant l'épreuve, parce que c'est encore votre course. La touche de validation, elle, le ramène si vous le voulez : c'est l'Alt+Tab du casque.

Il s'efface quelques secondes après la configuration de votre course, et le dit en partant : **Course lancée** — *Roule dans Automobilista 2. Ce panneau s'efface et revient tout seul avec ton résultat une fois la course réglée.* — puis **En attente de la fin de la course…** et un bouton **Précédent**. Quand la course est arbitrée, il revient tout seul.

Et il s'efface quand même, au bout d'une quarantaine de secondes, si la préparation n'est jamais confirmée — tentative abandonnée, ou jeu qui n'a jamais répondu. C'est volontaire aussi : un panneau garé sur un bouton **Start** que vous ne pourriez jamais atteindre serait pire que pas de panneau du tout.

## Le nombre dans le coin du panneau

Le panneau est une copie de la fenêtre de l'app, la barre supérieure vient donc avec. Sous votre nom, le coin affiche **COTE** avec un nombre à quatre chiffres, qui est votre Rating. Les points de réputation sont un nombre à part, affiché comme **REP** dans **Résultats**.

## Si quelque chose cloche

- **« L'application dit Connected mais il n'y a rien dans mon casque »** — le lien et le panneau sont deux choses distinctes. Vérifiez que vous avez appuyé sur **Jouer** avec **Mode de lancement du jeu** sur **VR**, que **Panneau overlay VR** affiche **Oui**, et que **Runtime VR** est sur **SteamVR** ou **Oculus VR** plutôt que sur **Choisir dans Steam**. Puis **Réglages** → **Support** → **Voir le journal**, qui nomme la raison.
- **« J'ai activé le panneau pendant que le jeu tournait et rien ne s'est passé »** — il est lu au lancement. La **Touche de validation VR** aussi. Relancez depuis **Jouer**.
- **« Quest 3 : ça marche en filaire et pas en sans-fil »** — ou l'inverse. Le bouton de runtime ne décide que de la façon dont Steam démarre le jeu ; le panneau que vous obtenez est décidé par ce que le jeu a chargé, et Link et Steam Link ne chargent pas la même chose. Les deux sont couverts : commencez par lire le journal plutôt que par changer le bouton.
- **« J'ai choisi SteamVR mais le jeu ne s'est jamais ouvert en VR »** — c'est l'entrée de lancement, pas le panneau. Relancez avec **Oculus VR** et voyez quelle entrée votre mode de transmission accepte.
- **« Panel size et Distance ne font rien »** — ils ne déplacent que le panneau SteamVR, et ils le déplacent sous vos yeux. Si rien ne bouge, vous êtes sur le panneau que le mod dessine à l'intérieur du jeu, où ces deux réglages ne sont pas encore raccordés.
- **« Rien dans le casque, et j'utilise OpenComposite »** - cela devrait marcher ; vérifiez que vous avez la dernière version et que **Panneau overlay VR** est sur **Oui**.
- **« Mon cockpit compense quand je lance le jeu depuis Steam, mais pas depuis l'application »** — vos outils surveillent le mode OpenXR, qu'aucune des deux options de runtime ne démarre. Passez par **Runtime VR** → **Choisir dans Steam** et choisissez l'entrée OpenXR dans la fenêtre de Steam. Rien n'apparaît dans le casque dans ce mode.
- **« Play a dit AMS2 didn't start in time, et Steam avait une fenêtre ouverte »** — cette fenêtre est le sélecteur de lancement de Steam qui attend une réponse. L'application ne peut pas y répondre, et elle continue d'écouter après le message.
- **« CHECK THE SETUP, et la voiture ou le circuit est faux »** — la fenêtre de bureau du jeu n'était pas devant pendant la préparation, ou quelque chose a été cliqué pendant. Ressortez plutôt que de démarrer cette course, mettez la fenêtre d'Automobilista 2 devant, et relancez.
- **« J'ai mis la fenêtre sans bordure dans l'assistant et les courses sortent encore à moitié appliquées en VR »** — l'assistant lit le réglage d'affichage de la fenêtre de bureau. Un lancement VR construit sa fenêtre à partir des propres réglages d'affichage VR du jeu, auxquels l'application ne touche pas.
- **« La souris s'échappe de la fenêtre du jeu au bout de quelques secondes »** — Automobilista 2 n'est pas en fenêtre sans bordure. La vérification de l'assistant n'a lieu qu'une fois et ne couvre que le côté bureau : une coche verte d'il y a des mois ne prouve rien aujourd'hui.
- **« Je n'ai cliqué sur rien et la course était quand même fausse »** - si **Clic au regard d’AMS2** est activé, le pointeur au regard du jeu se déclenche là où vous regardez. Il est désactivé par défaut.
- **« La course n'a pas compté »** — le panneau aurait affiché **SHARED MEMORY OFF** avant que vous n'appuyiez sur Start. Réglez-le dans les options du jeu et relancez le jeu une fois.
- **« Le panneau a disparu à l'instant où la course a démarré »** — c'est le comportement attendu. Il revient tout seul avec votre résultat. Pour le voir en cours de week-end, appuyez sur votre touche de validation.
- **« Le panneau affiche une image figée de l'application »** — c'est une copie vivante de la fenêtre de l'application : vérifiez donc qu'elle est toujours ouverte et non réduite.
## Voir aussi

- [Jouer en VR](FR-Playing-In-VR)
- [Naviguer sans souris](FR-Navigating-Without-A-Mouse)
- [Réglages AMS2 obligatoires](FR-Required-AMS2-Settings)
- [Se raccrocher à AMS2](FR-Linking-With-AMS2)
- [Réglages](FR-Settings)
- [L'écran de préparation de course](FR-Pre-Race)
- [Limites connues](FR-Known-Limitations)
- [Dépannage](FR-Troubleshooting)
- [Signaler un bug](FR-Reporting-A-Bug)

---

[English](VR-Troubleshooting) · [Español](ES-VR-Troubleshooting) · [Português](PT-VR-Troubleshooting) · [Italiano](IT-VR-Troubleshooting) · [Deutsch](DE-VR-Troubleshooting) · **Français** · [Русский](RU-VR-Troubleshooting) · [한국어](KO-VR-Troubleshooting)

_Zero to Apex 0.8.3 - page reviewed 2026-12-22._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
