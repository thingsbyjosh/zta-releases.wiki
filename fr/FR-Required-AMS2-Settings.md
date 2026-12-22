# Réglages AMS2 obligatoires

Deux réglages d'Automobilista 2 doivent être corrects pour qu'une carrière fonctionne : Shared Memory, et le mode de fenêtre. Le reste de cette page traite des réglages de course que le mod écrit dans le jeu à votre place, et de ce qui, dans le jeu, peut les contredire.

## Shared Memory

Dans AMS2, ouvrez **Options** → **System** et réglez **Shared Memory** sur **Project CARS 2** (pas une autre valeur). L'app vous avertit aussi quand un autre programme a créé ce canal mais que rien ne le remplit. Redémarrez ensuite le jeu : il n'ouvre ce canal qu'au démarrage, le redémarrage fait donc partie du réglage.

Ce canal est la façon dont le mod regarde votre course. Sans lui, il ne voit jamais la session commencer ni vous voit franchir la ligne : la course n'est donc pas arbitrée, et il n'y a ni résultat, ni dotation, ni **XP**, ni points de championnat. Vous la courez quand même. Elle ne compte simplement pas.

On vous le dit à trois endroits, et les trois disent la même chose :

- Dans l'application, un bandeau ambre en haut : **Shared Memory désactivée dans AMS2**, avec le chemin exact dedans. L'application ne le sait qu'une fois raccrochée à un AMS2 en cours : le bandeau apparaît donc après la connexion, pas avant. **Ignorer** le masque tant que l'application reste ouverte, et il revient tant que le réglage n'est pas activé.
- Dans le jeu, avant que vous n'appuyiez sur Start, la pastille en haut de l'écran passe à l'ambre : **SHARED MEMORY OFF** — *This race will NOT be scored: the mod cannot see it start or finish.* Celui-là l'emporte sur tous les autres messages que cette pastille peut afficher, parce que c'est le seul qui rende la course entière inutile.
- En VR, le même avertissement en ambre sur le panneau dans le casque, avec le chemin en dessous : *AMS2 > Options > System > Shared Memory = "Project CARS 2", then restart the game*.

Si des courses restent non notées après ce réglage, ouvrez **Voir le journal**, sur l'écran **Jouer** ou dans **Réglages** → **Support**. La ligne à chercher dit que le moteur n'a pas pu lire la mémoire partagée d'Automobilista 2 pendant tant de secondes alors que votre course de carrière tournait, et que cette course ne peut donc pas être notée. Elle finit en vous demandant d'envoyer le journal, et c'est la bonne chose à faire : le réglage est déjà activé, et il s'agit d'une panne encore traquée. [Signaler un bug](FR-Reporting-A-Bug) dit où l'envoyer.

## Fenêtre sans bordure, pas plein écran

AMS2 doit tourner en mode fenêtre sans bordure. Ni en plein écran, ni en fenêtre classique.

L'assistant de premier démarrage le vérifie à l'étape **Step 3 of 5**, **Exigence d'affichage** : *L'app recouvre la fenêtre du jeu en mode gestion, donc AMS2 doit tourner sans bordure.* Si c'est déjà réglé, vous obtenez un **Le mode sans bordure est activé.** vert et l'étape est faite. Sinon, vous obtenez **AMS2 n'est pas en mode sans bordure.** et deux boutons :

- **Corrige-le pour moi** écrit le réglage sans que vous ouvriez le jeu, après avoir copié le fichier de configuration d'affichage du jeu (`graphicsconfigdx11.xml`, dans votre dossier Documents d'Automobilista 2) en `.bak` juste à côté. AMS2 doit être fermé : avec le jeu en cours, le bouton est grisé et une ligne ambre indique **Ferme AMS2 d'abord pour que je puisse modifier la config d'affichage.**
- **Revérifier** relit le fichier, pour le cas où vous préférez faire le réglage vous-même dans les options d'affichage du jeu.

**Continuer** reste éteint tant que cette étape n'est pas au vert. Avec la recherche de votre jeu, c'est la seule chose de l'assistant que vous ne puissiez pas sauter.

Voici pourquoi. En mode gestion, l'application recouvre la fenêtre du jeu, et quand vous appuyez sur Race elle s'efface : elle se réduit, met AMS2 devant, et revient d'elle-même une fois la course terminée. C'est **Changement de focus auto**, dans **Réglages** → **Préférences de l'app**. Une fenêtre que le jeu possède en exclusivité ne peut pas être recouverte, et le focus ne peut pas lui être rendu proprement. Le symptôme habituel de l'erreur n'est pas un plantage : le focus fait des allers-retours entre les deux fenêtres et le pointeur s'échappe du jeu quelques secondes après que vous y êtes revenu.

Le contrôle n'a lieu qu'une fois, dans l'assistant. Si vous repassez AMS2 en plein écran des mois plus tard, rien dans l'application ne vous le dira — vous l'apprendrez par le pointeur.

Il n'y a pas de mode plein écran et aucun moyen de désactiver cette exigence : recouvrir la fenêtre du jeu et lui rendre le focus reposent tous deux dessus.

Ce que l'application ne fait pas, c'est rester par-dessus le jeu pendant que vous roulez. Avec **Changement de focus auto** sur **Automatique**, qui est la valeur livrée, elle est réduite depuis le lancement de la course jusqu'au retour d'AMS2 dans ses menus. Sur **Manuel** — et en VR avec **Panneau overlay VR** activé — elle vous laisse gérer les fenêtres, avec les commandes en haut à droite.

## Ce que le mod fait à votre Custom Race

Chaque course que vous lancez est écrite dans le **Custom Race** d'AMS2. L'application parcourt les menus du jeu et remplit cet écran.

Vous la regardez faire. D'abord **Ne touche à rien quelques secondes** : *On va parcourir les menus d'Automobilista 2 et écrire ta course dans Custom Race. Le jeu ne peut pas distinguer nos clics des tiens pendant ce temps, alors laisse-nous quelques secondes.* Et la règle qui va avec : *Ne touche ni à la souris, ni au clavier, ni au volant tant que tu ne vois pas TOUT PRÊT à l'écran. Un clic de ta part tombe dans le même menu et annule ce qu'on vient d'écrire.* Autrement dit : ne touchez à rien tant qu'**ALL SET** n'est pas à l'écran, car un seul de vos clics atterrit dans le même menu et défait ce qui vient d'être écrit.

Le jeu affiche ensuite **Setting up your race…** par-dessus la liste de ce qui est en train d'entrer : **Course**, **RIVALS**, **AI DIFFICULTY**, **WEATHER**, **START TIME**, **START**, **PIT RULES** et **PRACTICE / QUALI**. Un champ que vous avez mis sur **Hérité** (hérité) figure aussi dans la liste, avec **Your setup** pour valeur, afin que vous voyiez qu'il a été laissé tel quel exprès. Quand ce voile se lève, la pastille vous dit comment cela s'est passé :

- **ALL SET** — *Your race is configured. Some of it will not show here until the race loads, so do not worry if something looks wrong: leave it and hit Start.* Prenez cela au pied de la lettre : plusieurs valeurs n'apparaissent sur l'écran Custom Race qu'une fois la course chargée, et les corriger à la main est précisément la manière de casser une course qui allait bien.
- **CHECK THE SETUP** — *We could not apply everything. Check this before hitting Start:* suivi des groupes qui ne sont pas passés. Ils portent les mêmes noms que sur le voile, plus deux que le voile ne liste jamais parce que ce ne sont pas des réglages : **CAR** et **TRACK**. L'un ou l'autre dans cette liste signifie que la course n'est pas celle qu'annonce votre calendrier.

**Multiplicateurs automatiques**, dans **Réglages** → **Réglages de course**, a une ligne pour **Usure des pneus** (l'usure des pneus) et une pour **Consommation carburant** (la consommation), chacune sur **Oui** ou **Hérité**. Il n'y a pas de position Off : **Oui** augmente l'usure et la consommation sur les courses courtes pour que la stratégie compte encore, la distance complète reste telle quelle, et **Hérité** n'écrit rien, si bien que c'est votre propre valeur dans Custom Race qui s'applique. Les deux lignes finissent de la même façon : *Either way your global setting is restored after each race.*

Une chose pour après : si vous enchaînez sur du jeu en ligne, fermez d'abord l'application et relancez le jeu.

## Les préréglages, et ce que « Inherited » hérite vraiment

Deux choses peuvent décider des réglages de course à la place du mod, et toutes deux ressemblent à un mod qui déraille.

**Les préréglages du jeu.** Un préréglage filtre la liste des circuits et écrit ses propres règles dans Custom Race — le même écran que celui où nous écrivons. Il se repère facilement dans le jeu : quand l'un est actif, la liste des lieux sur l'écran des circuits est courte, et deux boutons supplémentaires apparaissent sous la photo du circuit, à côté de celui qui sélectionne le tracé, l'un appliquant les circuits par défaut du préréglage et l'autre désactivant le filtre. Coupez ce filtre avant de lancer une course depuis l'application. Si une course arrive avec une règle ou un circuit que vous n'avez pas choisis, c'est la première chose à regarder.

**Les champs hérités.** Dans **Réglages** → **Réglages de course**, le bloc **Auto ou Hérité** décide champ par champ qui commande : *Per field: Auto = the career sets it for you; Inherited = we leave it alone and your own Custom Race setup applies.* Les champs sont **Heure de départ** (l'heure de départ), **Progression du temps** (la progression du temps), **Type de départ** (le type de départ), **Règles de pit stop** (les règles d'arrêt), **Difficulté de l'IA** (le niveau d'IA) et **Essais et qualifications** (essais et qualifications). La note sous le bloc est la partie que les gens sautent : *S'applique aux courses du calendrier. La course de calibration, les essais de contrat et les événements spéciaux utilisent toujours leur propre configuration. Hérité signifie que le jeu garde la dernière valeur de ce champ dans Custom Race.* Cette dernière phrase inclut ce qu'un préréglage y a laissé la dernière fois que vous en avez utilisé un. Mettez ensemble un préréglage et deux ou trois champs hérités et vos courses sortent avec les règles de quelqu'un d'autre.

Un champ porte son exception. **Difficulté de l'IA** sur **Hérité** rend la force de l'IA au jeu partout sauf pour une course : *Gate qualifiers still force maximum AI* — c'est la manche marquée **TEST DE SUPERLICENCE**, qui tourne au maximum quel que soit votre réglage.

La météo ne fait pas partie de ce bloc. Elle a sa propre commande dans la section **Météo** du même écran : **Source météo**, où **Hérité** laisse ce que vous avez mis dans Custom Race, **Aléatoire** laisse le jeu tirer au sort, et **Tes choix** construit une progression à partir des conditions que vous cochez.

## La voiture de sécurité

**Réglages** → **Réglages de course**, dans le bloc **Multiplicateurs automatiques** : **Safety car / Full Course Yellow**, avec **Oui**, **Non** et **Hérité**. La valeur par défaut est **Oui**.

**Oui** impose la règle à toutes les courses lancées par l'application : un drapeau jaune sur tout le circuit peut être déployé après un incident en piste. Armé n'est pas garanti — c'est toujours le jeu qui juge si un incident en mérite un, et un après-midi sans accroc n'en verra donc jamais. **Non** la désactive partout. **Hérité** n'écrit pas la règle du tout : c'est ce que contient votre propre Custom Race qui s'applique, et un préréglage compte comme votre propre réglage.

Donc si vous voulez la voiture de sécurité disponible dans toutes vos courses, **Oui** est toute la réponse, et vous n'avez besoin de rien toucher dans le jeu. Si vous n'en voyez jamais, lisez cette ligne en premier : sur **Hérité**, le mod ne la demande tout simplement pas.

## Agressivité de l'IA sur AMS2 1.7.0

AMS2 1.7.0 sépare l'agressivité de l'IA en « contre l'IA » et « contre le joueur ». L'app écrit la même valeur dans les deux et vérifie les deux avant la course.

## Les lancements VR lisent une autre configuration d'affichage

La fenêtre sans bordure est un réglage d'écran plat. L'assistant lit et écrit la configuration d'affichage que le jeu utilise pour sa fenêtre de bureau, et c'est la seule à laquelle il touche. Quand vous lancez par **SteamVR**, par **Oculus VR**, ou vers le mode OpenXR d'AMS2 via **Choisir dans Steam**, le jeu construit sa fenêtre à partir de ses propres réglages d'affichage VR, que l'application ne lit ni ne corrige. Une coche verte dans l'assistant n'est donc pas une promesse concernant cette fenêtre-là.

Cela compte à cause de la façon dont une course est montée : le mod pilote les menus du jeu dans la fenêtre de bureau. Si cette fenêtre est réduite, cachée derrière autre chose, ou jamais dessinée, les écritures n'aboutissent qu'à moitié — ce qui vous revient sous la forme d'un **CHECK THE SETUP** avec une liste de groupes, ou d'une course avec la mauvaise voiture ou le mauvais circuit. Gardez le miroir de bureau d'AMS2 visible pendant que la préparation se déroule, et attendez **ALL SET** avant de toucher à quoi que ce soit.

Shared Memory est exactement la même exigence en VR, et l'avertissement correspondant apparaît sur le panneau dans le casque.

## Quand le mod ne peut rien dessiner dans le jeu

Si le voile et la pastille n'apparaissent jamais — pas de **Setting up your race…**, pas d'**ALL SET** — c'est qu'autre chose est accroché au moteur de rendu du jeu et que la surcouche dans le jeu n'est jamais dessinée.

Smooth Motion de NVIDIA est le cas connu : désactivez-le dans la NVIDIA App sous **Graphics** → **Automobilista 2** → **Smooth Motion**, puis relancez le jeu. Les surcouches de capture et de diffusion qui s'accrochent à DirectX peuvent faire la même chose.

Vous n'avez pas à deviner quel programme est en cause. **Réglages** → **Support** → **Voir le journal** le nomme.

## Ce qui exige de relancer AMS2

- Activer Shared Memory.
- La correction de la fenêtre sans bordure, qui s'écrit jeu fermé.
- Désactiver Smooth Motion.
- Changer **Max. de voitures en piste**, dans **Réglages** → **Performance** : *Nouvelle limite enregistrée. AMS2 la lit au démarrage — si le jeu est déjà ouvert, redémarre-le pour courir avec cette limite.*
- **Les grilles en piste sont dépassées**, seulement si cela apparaît : l'app recharge normalement les grilles sans redémarrage et ne vous interroge que si cela échoue. **Redémarrer AMS2** le fait pour vous.

## Si quelque chose cloche

- **« J'ai fini la course et elle n'a jamais compté »** — Shared Memory. Avant que vous n'appuyiez sur Start, la pastille dans le jeu affichait **SHARED MEMORY OFF**. Réglez-le dans AMS2 et relancez le jeu.
- **« La pastille dit CHECK THE SETUP »** — lisez la ligne du bas de la pastille : elle nomme les groupes qui ne sont pas passés. Un préréglage actif dans Custom Race, et en VR une fenêtre de bureau qui n'est pas à l'écran, sont les deux raisons habituelles.
- **« La souris n'arrête pas de sortir de la fenêtre du jeu au bout de quelques secondes »** — AMS2 n'est pas en fenêtre sans bordure.
- **« L'assistant refuse de me laisser continuer »** — **Exigence d'affichage** n'est pas au vert. Fermez AMS2 et appuyez sur **Corrige-le pour moi** ; l'étape passe au vert sur-le-champ. **Revérifier** sert quand vous avez fait le réglage vous-même dans le jeu.
- **« La course a démarré avec un circuit ou une règle que je n'ai pas choisis »** — un filtre de préréglage resté actif dans le jeu, ou ce champ réglé sur **Hérité** dans **Réglages** → **Réglages de course**.
- **« Je n'ai jamais de voiture de sécurité »** — regardez **Safety car / Full Course Yellow**. Sur **Hérité**, c'est la valeur du jeu qui décide ; **Oui** l'arme pour toutes les courses, même si le jeu doit encore juger qu'un incident la mérite.
- **« Rien n'apparaît dans le jeu : ni voile, ni pastille »** — quelque chose enveloppe le moteur de rendu. **Réglages** → **Support** → **Voir le journal** le nomme.
- **« J'ai mis la fenêtre sans bordure, mais le jeu s'ouvre encore en plein écran en VR »** — les lancements VR lisent leurs propres réglages d'affichage, auxquels l'assistant ne touche pas.
- **« La fenêtre sans bordure me coûte des images par seconde par rapport au plein écran »** — elle est obligatoire et il n'existe pas de mode plein écran. Sur **Automatique**, l'application est réduite pendant toute la course : elle ne dessine donc rien par-dessus le jeu pendant que vous roulez. Le levier dont vous disposez est **Réglages** → **Performance** → **Max. de voitures en piste**.

## Voir aussi

- [Installation](FR-Installing)
- [Se raccrocher à AMS2](FR-Linking-With-AMS2)
- [L'écran de préparation de course](FR-Pre-Race)
- [Signaler un bug](FR-Reporting-A-Bug)
- [Réglages](FR-Settings)
- [Météo et format de course](FR-Weather-And-Race-Format)
- [Jouer en VR](FR-Playing-In-VR)
- [Dépannage de la VR](FR-VR-Troubleshooting)
- [Dépannage](FR-Troubleshooting)
- [Limites connues](FR-Known-Limitations)

---

[English](Required-AMS2-Settings) · [Español](ES-Required-AMS2-Settings) · [Português](PT-Required-AMS2-Settings) · [Italiano](IT-Required-AMS2-Settings) · [Deutsch](DE-Required-AMS2-Settings) · **Français** · [Русский](RU-Required-AMS2-Settings) · [한국어](KO-Required-AMS2-Settings)

_Zero to Apex 0.8.3 - page reviewed 2026-12-22._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
