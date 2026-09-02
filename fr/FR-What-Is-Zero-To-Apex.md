# Qu'est-ce que Zero to Apex

Zero to Apex est un mode carrière pour Automobilista 2 : une application séparée qui tourne à côté du jeu, vous fait démarrer sans contrat et avec zéro réputation, et vous oblige à mériter chaque marche. Le premier écran de son assistant de configuration la présente ainsi : *A living career layer for Automobilista 2*.

## Ce qu'il ajoute, et ce à quoi il ne touche pas

AMS2 a déjà les voitures, les circuits et la course. Ce qu'il n'a pas, c'est une raison de s'engager dans une course plutôt qu'une autre. C'est cette part-là que Zero to Apex apporte :

- Un calendrier qui n'avance que dans un sens. **Race** (l'onglet du calendrier) étale la saison jour par jour sous **Continuous clock · manage your schedule**, et une date passée reste derrière vous.
- Des contrats. Les équipes vous proposent des baquets, vous les négociez, et soit vous tenez l'objectif, soit vous perdez le volant.
- L'argent. Chaque course a des frais d'engagement et une dotation, et vous pouvez terminer une saison plus pauvre qu'à son début.
- Une échelle de sept niveaux, de **Karting & Club** jusqu'à **Works** (l'usine), et des barrières qui décident quelles séries vous acceptent.
- Un paddock qui bouge tout seul. Les pilotes IA ont des contrats, changent d'équipe, prennent leur retraite et montent en grade, que vous regardiez ou non.

Le pilotage, lui, reste intact. Chaque course est une course AMS2 ordinaire, dans votre propre jeu, avec votre volant, vos aides et vos réglages. L'application écrit la course dans le **Custom Race** du jeu à votre place, s'efface, et relit le résultat quand vous avez fini.

## Un week-end de course, du début à la fin

Une course passe avant tout cela. Sur une carrière neuve, **Race** ne contient aucun calendrier : l'onglet ne tient qu'une **Calibration race**, voiture et circuit déjà choisis, et un seul bouton, **Start calibration**. Faites-la, et le calendrier apparaît.

1. Ouvrez **Race**. Les manches sont groupées par jour. Chaque carte porte la catégorie, le circuit, la distance, la taille de la grille et une pastille dorée **PRIZE** (la dotation) ; une manche verrouillée dit ce qu'elle exige, avec des formules comme **Requires superlicense** ou **Requires DLC**. Appuyez sur **ENTER →**.
2. L'écran d'avant-course chiffre le week-end. **RACE LENGTH** vous laisse réduire la distance, le panneau des coûts affiche le **estimated total race cost**, le total estimé, et vous choisissez la voiture : une de **YOUR GARAGE**, votre garage, ou une des **AVAILABLE FOR THIS EVENT**, disponibles pour l'épreuve, que vous achetez (**BUY**) ou louez (**RENT**). **RACE THIS CAR** lance tout.
3. L'application écrit la course dans le **Custom Race** d'AMS2, s'efface d'elle-même et vous dit **Switch to Automobilista 2 to drive. Your result appears here once the race settles.**
4. Vous la courez dans AMS2, jusqu'au bout.
5. Une fois la course arbitrée par le mod, l'application affiche **Race scored** : *Your result is in. Exit the race in Automobilista 2 to get back to the main menu, and it opens here.* Franchir la ligne ne suffit pas — l'écran de résultats attend que vous soyez revenu au menu principal d'AMS2.
6. **Results** s'ouvre : votre place à l'arrivée, l'argent détaillé ligne par ligne, et les cartes **ELO**, **REP** et **EXP** qui disent ce que la course a fait à votre carrière.

Une journée peut porter plus d'une manche, et quand c'est le cas le calendrier y imprime **One race per day** : entrer dans l'une transforme l'autre en abandon. Tout le reste — réparations, versements des sponsors, classement, humeur de votre équipe à votre égard — découle de ce résultat sans que vous ayez à faire quoi que ce soit.

## Deux programmes, une seule carrière

L'application ne remplace pas AMS2 et ne tourne pas sans lui. Appuyez sur **Play** et elle lance le jeu via Steam puis s'y raccroche. Elle ne peut pas se raccrocher à un jeu déjà ouvert : dans ce cas le bouton affiche **Restart AMS2**, et l'appui s'explique — *Windows only reads the overlay file when the game starts, so it has to be restarted. Any race in progress will be lost.* — avant de devenir **Yes, close and restart**. Donc lancez AMS2 depuis l'application, pas depuis Steam.

Deux choses doivent être correctes dans AMS2, et l'application vérifie les deux. Le jeu doit tourner en fenêtre sans bordure, parce que l'application recouvre la fenêtre du jeu pendant que vous gérez votre carrière. Et **Shared Memory** doit être réglé sur **Project CARS 2** dans les options du jeu — sans quoi, pour reprendre l'avertissement, *the mod can't read results or settle your races*.

À la première ouverture, un assistant en cinq étapes choisit votre langue, trouve votre installation et votre dossier utilisateur du jeu, vérifie le mode d'affichage, propose de fabriquer les photos de voitures et les plans de circuits à partir de votre propre copie du jeu, et se termine sur **Your career**. Les images sont l'étape lente, et c'est celle que vous pouvez sauter : l'application tourne avec des images provisoires tant que vous ne les générez pas, et **Settings** → **Game assets** s'en charge plus tard avec **Regenerate**.

Pour mettre vos rivaux en piste, le mod écrit ses propres grilles d'IA dans votre dossier utilisateur AMS2, en sauvegardant tout fichier que vous y aviez déjà. **Settings** → **Game files** propose un bouton **Restore originals** qui remet les vôtres et retire ceux du mod — fermez AMS2 d'abord, car le jeu garde ces fichiers ouverts tant qu'il tourne. AMS2 ne lit les grilles qu'au démarrage : quand des pilotes changent de baquet, l'application affiche donc un bandeau et un bouton **Restart AMS2 now**.

Votre carrière n'est pas rangée dans votre sauvegarde AMS2. Elle vit dans son propre dossier, `%LOCALAPPDATA%\ZeroToApex`, et c'est pour cela que mettre le jeu à jour ne met pas votre progression en danger. Vous pouvez mener plusieurs carrières en parallèle : **Settings** → **Profiles** tient une sauvegarde par profil, en mode **Career** ou en **Sandbox**, que l'application décrit comme *everything unlocked from the start plus 10,000,000 CR. No calibration race.*

## L'application, onglet par onglet

Treize onglets courent en haut de la fenêtre, dans cet ordre.

| Onglet | À quoi il sert |
|---|---|
| [Le Hub](FR-Hub) | Votre carrière d'un coup d'œil : contrats, crédits, rating, ce qui arrive. |
| [Race](FR-Race) | Le calendrier maître. C'est de là que partent les courses. |
| [L'arbre](FR-Tree) | Toute l'échelle en une seule grille, discipline par discipline, avec ce qu'exige chaque série verrouillée. |
| [Championships](FR-Championships) | Les saisons où vous êtes engagé, celles que vous pourriez rejoindre, et les classements. |
| [Temps de course](FR-Times) | Toutes les courses que vous avez disputées, avec la grille complète et les temps au tour. |
| [**Paddock**](FR-Paddock) | Les offres, qui pilote où et jusqu'à quand, et ce à quoi vous êtes engagé. Trois sous-onglets : **OPPORTUNITIES**, **THE PADDOCK**, **MY CONTRACTS**. |
| [**Sponsors**](FR-Sponsors) | Vos cartes de sponsors : celles qui rapportent et celles qui sont sur le banc. |
| [**Memories**](FR-Memories) | Les époques historiques. Vous entrez dans l'une d'elles dès que vous possédez une voiture qui en vient. |
| [**Profile**](FR-Profile) | Votre palmarès complet : tranche de rating, rang mondial, arc de carrière, superlicences. |
| [**Inbox**](FR-Inbox) | Le courrier d'Atenea, votre manager, plus les offres, les renouvellements et les interviews de presse. |
| [**Garage**](FR-Garage) | Les voitures que vous possédez. Un baquet d'équipe vous prête une voiture ; en posséder une vous laisse vous engager par vous-même. |
| [**Skins**](FR-Skins) | Les livrées de vos voitures, et les packs que vous pouvez installer dans le jeu. |
| [**Settings**](FR-Settings) | Difficulté, préférences de l'application, profils, fichiers et images du jeu, votre compte et le journal d'assistance. |

Il n'y a pas d'onglet **Market**. Le marché des pilotes vit dans **Paddock**, sur son premier sous-onglet, **OPPORTUNITIES** — c'est là qu'arrivent les offres et c'est là que le reste de l'application vous envoie quand elle vous dit d'aller les regarder. [L'écran **Market**](FR-Market) en traite.

Certains écrans ne sont pas des onglets et n'apparaissent qu'au bon moment : [L'écran de préparation de course](FR-Pre-Race) avant de sortir, [L'écran de négociation](FR-Negotiation) quand vous répondez à une offre, [La course d'essai](FR-Tryouts) quand une équipe veut d'abord vous voir rouler, [La boutique de sponsors](FR-Card-Shop) après un podium, et [Le changement de saison](FR-Season-Rollover) fin décembre.

## Rating et réputation, et une étiquette qui ment

La carrière tourne sur deux nombres distincts, et c'est là que la plupart des nouveaux venus se perdent.

Votre **Rating** est votre niveau sportif. Il part de 1250, il a toujours quatre chiffres, et il bouge selon les pilotes que vous devancez. Votre **réputation** dit à quel point on vous connaît, et se compte en points. Elle part de 0, reste longtemps petite, et bouge selon vos places à l'arrivée et ce que vous dites à la presse.

Le coin supérieur droit de l'application, sous votre nom, affiche l'étiquette **REP** suivie d'un nombre à quatre chiffres. **Ce nombre est votre Rating, pas vos points de réputation.** L'étiquette est mal placée et sera corrigée. En attendant, lisez ce coin comme votre Rating ; vos points de réputation sont le petit chiffre dans **Paddock** → **OPPORTUNITIES**, sous le titre **REPUTATION**. [Glossaire](FR-Glossary) pose les deux échelles côte à côte, avec l'**XP**, qui est encore un troisième nombre et le seul à faire monter votre niveau de carrière.

## Ce qu'il ne fait pas

Il ne pilote pas à votre place et ne décide pas de votre course. Chaque résultat qu'il arbitre est un résultat que vous avez produit dans AMS2.

Il ne vous offre pas du contenu que vous ne possédez pas. Une manche dont les voitures dépendent d'un pack que vous n'avez pas acheté est verrouillée et affiche **Requires DLC**, avec le nom du pack à côté. En revanche, une manche dont le *circuit* appartient à un pack que vous n'avez pas n'est pas verrouillée : elle est déplacée sur un circuit que vous possédez et porte un badge **swapped** ; survolez le badge et il vous dit sur quel circuit elle aurait dû se courir et de quel pack celui-ci dépend. **Settings** → **Content & DLC** liste ce qu'il a trouvé dans votre installation.

Il ne touche pas aux voitures, aux circuits ni à la physique du jeu. Ce qu'il ajoute dans vos dossiers AMS2, ce sont ses propres grilles d'IA, plus le réglage d'affichage si vous lui avez demandé de le corriger pour vous — et il garde une sauvegarde des deux. **Restore originals** vous rend les grilles.

## Si quelque chose cloche

- **« Le coin affiche REP mais ce nombre ressemble à mon ELO »** — c'est votre Rating. L'étiquette est fausse et sera corrigée. Vos points de réputation sont dans **Paddock** → **OPPORTUNITIES**, sous **REPUTATION**.
- **« J'ai franchi la ligne et l'application attend toujours »** — si elle affiche **Race scored**, quittez la session dans AMS2 et revenez au menu principal du jeu : l'écran de résultats s'ouvre là. Si rien n'est jamais arbitré, vérifiez **Shared Memory** dans les options d'AMS2. Il doit indiquer **Project CARS 2**, et le jeu doit être relancé après le changement.
- **« J'ai lancé AMS2 depuis Steam et l'application refuse de s'y raccrocher »** — elle ne peut pas se raccrocher à un jeu déjà en cours. Le bouton devient **Restart AMS2** ; deux appuis et il ferme AMS2 puis le relance pour vous. La prochaine fois, appuyez d'abord sur **Play** dans l'application.
- **« Les pilotes en piste ne sont pas ceux que l'application annonçait »** — AMS2 ne lit les grilles qu'au démarrage. Relancez le jeu ; l'application affiche un bandeau avec un bouton **Restart AMS2 now** quand c'est la raison.
- **« L'application dit que ma version d'AMS2 n'est pas prise en charge »** — une mise à jour du jeu est arrivée avant celle du mod. Cherchez plutôt une mise à jour du mod que de forcer le passage : tourner sur une version non validée peut faire planter le jeu.
- **« Je gagne des courses que je n'ai jamais disputées »** — **Race simulation (debug)** est activé dans **Settings**, et une pastille **SIM** reste dans la barre du haut tant que c'est le cas. Cette option fabrique un résultat en quelques secondes pour tester la progression de carrière, et saute entièrement le pilotage.
- **« Une manche dit qu'elle se court ailleurs et je crois qu'elle est verrouillée »** — un badge **swapped** n'est pas un verrou. La manche se court bel et bien, sur un circuit que vous possédez, parce que celui du calendrier appartient à un pack que vous n'avez pas. Une manche verrouillée affiche **Requires DLC** à la place.
- **« L'application recouvre la fenêtre de mon jeu »** — c'est le mode gestion, et c'est pour cela qu'AMS2 doit tourner en fenêtre sans bordure. Elle s'efface d'elle-même quand une course se lance.

## Voir aussi

- [Configuration requise et compatibilité](FR-Requirements-And-Compatibility)
- [Installation](FR-Installing)
- [Se raccrocher à AMS2](FR-Linking-With-AMS2)
- [Réglages AMS2 obligatoires](FR-Required-AMS2-Settings)
- [Créer votre pilote](FR-Creating-Your-Driver)
- [La course de calibration](FR-The-Calibration-Race)
- [Votre première course, du début à la fin](FR-Your-First-Race-Start-To-Finish)
- [Glossaire](FR-Glossary)
- [L'échelle et l'accès aux séries](FR-The-Ladder-And-Series-Access)
- [Où vit votre sauvegarde](FR-Where-Your-Save-Lives)
- [Limites connues](FR-Known-Limitations)

---

[English](What-Is-Zero-To-Apex) · [Español](ES-What-Is-Zero-To-Apex) · [Português](PT-What-Is-Zero-To-Apex) · [Italiano](IT-What-Is-Zero-To-Apex) · [Deutsch](DE-What-Is-Zero-To-Apex) · **Français** · [Русский](RU-What-Is-Zero-To-Apex) · [한국어](KO-What-Is-Zero-To-Apex)

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
