# Réglages AMS2 obligatoires

Deux réglages d'Automobilista 2 doivent être corrects pour qu'une carrière fonctionne : Shared Memory, et le mode de fenêtre. Le reste de cette page traite des réglages de course que le mod écrit dans le jeu à votre place, et de ce qui, dans le jeu, peut les contredire.

## Shared Memory

Dans AMS2, ouvrez **Options** → **System** et réglez **Shared Memory** sur **Project CARS 2**. Relancez ensuite le jeu : il n'ouvre ce canal qu'au démarrage, le redémarrage fait donc partie du réglage.

Ce canal est la façon dont le mod regarde votre course. Sans lui, il ne voit jamais la session commencer ni vous voit franchir la ligne : la course n'est donc pas arbitrée, et il n'y a ni résultat, ni dotation, ni **XP**, ni points de championnat. Vous la courez quand même. Elle ne compte simplement pas.

On vous le dit à trois endroits, et les trois disent la même chose :

- Dans l'application, un bandeau ambre en haut : **Shared Memory disabled in AMS2**, avec le chemin exact dedans. L'application ne le sait qu'une fois raccrochée à un AMS2 en cours : le bandeau apparaît donc après la connexion, pas avant. **Dismiss** le masque tant que l'application reste ouverte, et il revient tant que le réglage n'est pas activé.
- Dans le jeu, avant que vous n'appuyiez sur Start, la pastille en haut de l'écran passe à l'ambre : **SHARED MEMORY OFF** — *This race will NOT be scored: the mod cannot see it start or finish.* Celui-là l'emporte sur tous les autres messages que cette pastille peut afficher, parce que c'est le seul qui rende la course entière inutile.
- En VR, le même avertissement en ambre sur le panneau dans le casque, avec le chemin en dessous : *AMS2 > Options > System > Shared Memory = "Project CARS 2", then restart the game*.

Si des courses restent non arbitrées après ce réglage, ouvrez **Settings** → **Support** → **View log**. La ligne à chercher dit que le moteur n'a pas pu lire la mémoire partagée d'Automobilista 2 pendant tant de secondes alors que votre course de carrière était en cours, et que cette course ne peut donc pas être arbitrée. Elle se termine en vous demandant d'envoyer le journal, et c'est bien ce qu'il faut en faire : le réglage est déjà bon, et cette panne-là est encore à la poursuite. [Signaler un bug](FR-Reporting-A-Bug) dit où l'envoyer.

## Fenêtre sans bordure, pas plein écran

AMS2 doit tourner en mode fenêtre sans bordure. Ni en plein écran, ni en fenêtre classique.

L'assistant de premier démarrage le vérifie à l'**Step 3 of 5**, **Display requirement** : *The app covers the game window in management mode, so AMS2 must run in borderless.* Si c'est déjà réglé, vous obtenez un **Borderless is enabled.** vert et l'étape est faite. Sinon, vous obtenez **AMS2 is not in borderless mode.** et deux boutons :

- **Fix it for me** écrit le réglage sans que vous ouvriez le jeu, après avoir copié le fichier de configuration d'affichage du jeu (`graphicsconfigdx11.xml`, dans votre dossier Documents d'Automobilista 2) en `.bak` juste à côté. AMS2 doit être fermé : avec le jeu en cours, le bouton est grisé et une ligne ambre indique **Close AMS2 first so I can edit the display config.**
- **Re-check** relit le fichier, pour le cas où vous préférez faire le réglage vous-même dans les options d'affichage du jeu.

**Continue** reste éteint tant que cette étape n'est pas au vert. Avec la recherche de votre jeu, c'est la seule chose de l'assistant que vous ne puissiez pas sauter.

Voici pourquoi. En mode gestion, l'application recouvre la fenêtre du jeu, et quand vous appuyez sur Race elle s'efface : elle se réduit, met AMS2 devant, et revient d'elle-même une fois la course terminée. C'est **Auto-switch focus**, dans **Settings** → **App preferences**. Une fenêtre que le jeu possède en exclusivité ne peut pas être recouverte, et le focus ne peut pas lui être rendu proprement. Le symptôme habituel de l'erreur n'est pas un plantage : le focus fait des allers-retours entre les deux fenêtres et le pointeur s'échappe du jeu quelques secondes après que vous y êtes revenu.

Le contrôle n'a lieu qu'une fois, dans l'assistant. Si vous repassez AMS2 en plein écran des mois plus tard, rien dans l'application ne vous le dira — vous l'apprendrez par le pointeur.

Il n'y a pas de mode plein écran et aucun moyen de désactiver cette exigence : recouvrir la fenêtre du jeu et lui rendre le focus reposent tous deux dessus.

Ce que l'application ne fait pas, c'est rester par-dessus le jeu pendant que vous roulez. Avec **Auto-switch focus** sur **Automatic**, qui est la valeur livrée, elle est réduite depuis le lancement de la course jusqu'au retour d'AMS2 dans ses menus. Sur **Manual** — et en VR avec **VR overlay panel** activé — elle vous laisse gérer les fenêtres, avec les commandes en haut à droite.

## Ce que le mod fait à votre Custom Race

Chaque course que vous lancez est écrite dans le **Custom Race** d'AMS2. L'application parcourt les menus du jeu et remplit cet écran.

Vous la regardez faire. D'abord **Hands off for a few seconds** : *We're about to walk through Automobilista 2's menus and write your race into Custom Race. The game can't tell our clicks from yours while that happens, so give us a few seconds.* Et la règle qui va avec : *Don't touch the mouse, keyboard or wheel until you see ALL SET on screen. One click of yours lands in the same menu and undoes what we just wrote.* Autrement dit : ne touchez à rien tant que **ALL SET** n'est pas à l'écran, car un seul de vos clics atterrit dans le même menu et défait ce qui vient d'être écrit.

Le jeu affiche ensuite **Setting up your race…** par-dessus la liste de ce qui est en train d'entrer : **RACE**, **RIVALS**, **AI DIFFICULTY**, **WEATHER**, **START TIME**, **START**, **PIT RULES** et **PRACTICE / QUALI**. Un champ que vous avez mis sur **Inherited** (hérité) figure aussi dans la liste, avec **Your setup** pour valeur, afin que vous voyiez qu'il a été laissé tel quel exprès. Quand ce voile se lève, la pastille vous dit comment cela s'est passé :

- **ALL SET** — *Your race is configured. Some of it will not show here until the race loads, so do not worry if something looks wrong: leave it and hit Start.* Prenez cela au pied de la lettre : plusieurs valeurs n'apparaissent sur l'écran Custom Race qu'une fois la course chargée, et les corriger à la main est précisément la manière de casser une course qui allait bien.
- **CHECK THE SETUP** — *We could not apply everything. Check this before hitting Start:* suivi des groupes qui ne sont pas passés. Ils portent les mêmes noms que sur le voile, plus deux que le voile ne liste jamais parce que ce ne sont pas des réglages : **CAR** et **TRACK**. L'un ou l'autre dans cette liste signifie que la course n'est pas celle qu'annonce votre calendrier.

**Auto race multipliers**, dans **Settings** → **Race setup**, a une ligne pour **Tyre wear** (l'usure des pneus) et une pour **Fuel usage** (la consommation), chacune sur **On** ou **Inherited**. Il n'y a pas de position Off : **On** augmente l'usure et la consommation sur les courses courtes pour que la stratégie compte encore, la distance complète reste telle quelle, et **Inherited** n'écrit rien, si bien que c'est votre propre valeur dans Custom Race qui s'applique. Les deux lignes finissent de la même façon : *Either way your global setting is restored after each race.*

Une chose pour après : si vous enchaînez sur du jeu en ligne, fermez d'abord l'application et relancez le jeu.

## Les préréglages, et ce que « Inherited » hérite vraiment

Deux choses peuvent décider des réglages de course à la place du mod, et toutes deux ressemblent à un mod qui déraille.

**Les préréglages du jeu.** Un préréglage filtre la liste des circuits et écrit ses propres règles dans Custom Race — le même écran que celui où nous écrivons. Il se repère facilement dans le jeu : quand l'un est actif, la liste des lieux sur l'écran des circuits est courte, et deux boutons supplémentaires apparaissent sous la photo du circuit, à côté de celui qui sélectionne le tracé, l'un appliquant les circuits par défaut du préréglage et l'autre désactivant le filtre. Coupez ce filtre avant de lancer une course depuis l'application. Si une course arrive avec une règle ou un circuit que vous n'avez pas choisis, c'est la première chose à regarder.

**Les champs hérités.** Dans **Settings** → **Race setup**, le bloc **Auto or Inherited** décide champ par champ qui commande : *Per field: Auto = the career sets it for you; Inherited = we leave it alone and your own Custom Race setup applies.* Les champs sont **Start time** (l'heure de départ), **Time progression** (la progression du temps), **Start type** (le type de départ), **Pit rules** (les règles d'arrêt), **AI difficulty** (le niveau d'IA) et **Practice & qualifying** (essais et qualifications). La note sous le bloc est la partie que les gens sautent : *Applies to calendar races. The calibration race, contract trials and special events always use their own setup. Inherited means the game keeps whatever that field was last set to in Custom Race.* Cette dernière phrase inclut ce qu'un préréglage y a laissé la dernière fois que vous en avez utilisé un. Mettez ensemble un préréglage et deux ou trois champs hérités et vos courses sortent avec les règles de quelqu'un d'autre.

Un champ porte son exception. **AI difficulty** sur **Inherited** rend la force de l'IA au jeu partout sauf pour une course : *Gate qualifiers still force maximum AI* — c'est la manche marquée **SUPERLICENSE TEST**, qui tourne au maximum quel que soit votre réglage.

La météo ne fait pas partie de ce bloc. Elle a sa propre commande dans la section **Weather** du même écran : **Weather source**, où **Inherited** laisse ce que vous avez mis dans Custom Race, **Random** laisse le jeu tirer au sort, et **Your picks** construit une progression à partir des conditions que vous cochez.

## La voiture de sécurité

**Settings** → **Race setup**, dans le bloc **Auto race multipliers** : **Safety car / Full Course Yellow**, avec **On**, **Off** et **Inherited**. La valeur par défaut est **On**.

**On** impose la règle à toutes les courses lancées par l'application : un drapeau jaune sur tout le circuit peut être déployé après un incident en piste. Armé n'est pas garanti — c'est toujours le jeu qui juge si un incident en mérite un, et un après-midi sans accroc n'en verra donc jamais. **Off** la désactive partout. **Inherited** n'écrit pas la règle du tout : c'est ce que contient votre propre Custom Race qui s'applique, et un préréglage compte comme votre propre réglage.

Donc si vous voulez la voiture de sécurité disponible dans toutes vos courses, **On** est toute la réponse, et vous n'avez besoin de rien toucher dans le jeu. Si vous n'en voyez jamais, lisez cette ligne en premier : sur **Inherited**, le mod ne la demande tout simplement pas.

## Les lancements VR lisent une autre configuration d'affichage

La fenêtre sans bordure est un réglage d'écran plat. L'assistant lit et écrit la configuration d'affichage que le jeu utilise pour sa fenêtre de bureau, et c'est la seule à laquelle il touche. Quand vous lancez par **SteamVR**, par **Oculus VR**, ou vers le mode OpenXR d'AMS2 via **Choose in Steam**, le jeu construit sa fenêtre à partir de ses propres réglages d'affichage VR, que l'application ne lit ni ne corrige. Une coche verte dans l'assistant n'est donc pas une promesse concernant cette fenêtre-là.

Cela compte à cause de la façon dont une course est montée : le mod pilote les menus du jeu dans la fenêtre de bureau. Si cette fenêtre est réduite, cachée derrière autre chose, ou jamais dessinée, les écritures n'aboutissent qu'à moitié — ce qui vous revient sous la forme d'un **CHECK THE SETUP** avec une liste de groupes, ou d'une course avec la mauvaise voiture ou le mauvais circuit. Gardez le miroir de bureau d'AMS2 visible pendant que la préparation se déroule, et attendez **ALL SET** avant de toucher à quoi que ce soit.

Shared Memory est exactement la même exigence en VR, et l'avertissement correspondant apparaît sur le panneau dans le casque.

## Quand le mod ne peut rien dessiner dans le jeu

Si le voile et la pastille n'apparaissent jamais — pas de **Setting up your race…**, pas de **ALL SET** — c'est qu'autre chose est accroché au moteur de rendu du jeu et que la surcouche dans le jeu n'est jamais dessinée.

Smooth Motion de NVIDIA est le cas connu : désactivez-le dans la NVIDIA App sous **Graphics** → **Automobilista 2** → **Smooth Motion**, puis relancez le jeu. Les surcouches de capture et de diffusion qui s'accrochent à DirectX peuvent faire la même chose.

Vous n'avez pas à deviner quel programme est en cause. **Settings** → **Support** → **View log** le nomme.

## Ce qui exige de relancer AMS2

- Activer Shared Memory.
- La correction de la fenêtre sans bordure, qui s'écrit jeu fermé.
- Désactiver Smooth Motion.
- Changer **Most cars on track**, dans **Settings** → **Performance** : *New limit saved. AMS2 reads it when it starts — if the game is open right now, restart it to race with this limit.*
- Le bandeau **The grids on track are out of date** : des pilotes ont changé de baquet pendant que le jeu tournait, et AMS2 ne lit les grilles qu'à son lancement. Le bandeau porte un bouton **Restart AMS2 now** qui s'en charge.

## Si quelque chose cloche

- **« J'ai fini la course et elle n'a jamais compté »** — Shared Memory. Avant que vous n'appuyiez sur Start, la pastille dans le jeu affichait **SHARED MEMORY OFF**. Réglez-le dans AMS2 et relancez le jeu.
- **« La pastille dit CHECK THE SETUP »** — lisez la ligne du bas de la pastille : elle nomme les groupes qui ne sont pas passés. Un préréglage actif dans Custom Race, et en VR une fenêtre de bureau qui n'est pas à l'écran, sont les deux raisons habituelles.
- **« La souris n'arrête pas de sortir de la fenêtre du jeu au bout de quelques secondes »** — AMS2 n'est pas en fenêtre sans bordure.
- **« L'assistant refuse de me laisser continuer »** — **Display requirement** n'est pas au vert. Fermez AMS2 et appuyez sur **Fix it for me** ; l'étape passe au vert sur-le-champ. **Re-check** sert quand vous avez fait le réglage vous-même dans le jeu.
- **« La course a démarré avec un circuit ou une règle que je n'ai pas choisis »** — un filtre de préréglage resté actif dans le jeu, ou ce champ réglé sur **Inherited** dans **Settings** → **Race setup**.
- **« Je n'ai jamais de voiture de sécurité »** — regardez **Safety car / Full Course Yellow**. Sur **Inherited**, c'est la valeur du jeu qui décide ; **On** l'arme pour toutes les courses, même si le jeu doit encore juger qu'un incident la mérite.
- **« Rien n'apparaît dans le jeu : ni voile, ni pastille »** — quelque chose enveloppe le moteur de rendu. **Settings** → **Support** → **View log** le nomme.
- **« J'ai mis la fenêtre sans bordure, mais le jeu s'ouvre encore en plein écran en VR »** — les lancements VR lisent leurs propres réglages d'affichage, auxquels l'assistant ne touche pas.
- **« La fenêtre sans bordure me coûte des images par seconde par rapport au plein écran »** — elle est obligatoire et il n'existe pas de mode plein écran. Sur **Automatic**, l'application est réduite pendant toute la course : elle ne dessine donc rien par-dessus le jeu pendant que vous roulez. Le levier dont vous disposez est **Settings** → **Performance** → **Most cars on track**.

## Voir aussi

- [Installation](FR-Installing)
- [Se raccrocher à AMS2](FR-Linking-With-AMS2)
- [L'écran de préparation de course](FR-Pre-Race)
- [Signaler un bug](FR-Reporting-A-Bug)
- [**Settings**](FR-Settings)
- [Météo et format de course](FR-Weather-And-Race-Format)
- [Jouer en VR](FR-Playing-In-VR)
- [Dépannage de la VR](FR-VR-Troubleshooting)
- [Dépannage](FR-Troubleshooting)
- [Limites connues](FR-Known-Limitations)

---

[English](Required-AMS2-Settings) · [Español](ES-Required-AMS2-Settings) · [Português](PT-Required-AMS2-Settings) · [Italiano](IT-Required-AMS2-Settings) · [Deutsch](DE-Required-AMS2-Settings) · **Français** · [Русский](RU-Required-AMS2-Settings) · [한국어](KO-Required-AMS2-Settings)

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
