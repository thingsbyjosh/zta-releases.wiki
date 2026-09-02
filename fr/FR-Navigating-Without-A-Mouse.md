# Naviguer sans souris

Tous les écrans de l'application se pilotent aux flèches du clavier, à la manette ou au volant, ou avec le pointeur de votre casque. Rien n'y est réservé à la souris.

## Le clavier est toujours actif

Les flèches déplacent le focus vers l'élément le plus proche dans la direction que vous pressez, en gardant la ligne ou la colonne plutôt que de partir en diagonale. Un cadre marque où vous êtes. Il disparaît dès que vous touchez la souris, parce qu'avec un pointeur à l'écran vous n'en avez pas besoin, et il revient à la touche suivante.

**Entrée** active ce sur quoi le cadre se trouve. **Échap** ferme ce qui est ouvert.

Déplacer le focus fait défiler pour vous. Quand l'entrée suivante d'une liste est sous la ligne de flottaison, l'application la ramène à l'écran : un long calendrier se parcourt donc à la flèche du bas plutôt qu'à la barre de défilement.

**Q** et **E** passent d'un onglet à l'autre dans la barre du haut, en bouclant aux extrémités. Les flèches ne sautent jamais entre les onglets, et c'est délibéré : elles restent dans le contenu de l'écran où vous êtes, si bien qu'il n'y a jamais de doute sur ce que vous pointez, l'onglet ou ce qu'il affiche. Une étiquette là-haut mérite d'être lue attentivement au passage : **REP** suivi d'un nombre à quatre chiffres, sous votre nom, est votre Rating, pas vos points de réputation. L'étiquette est au mauvais endroit et elle sera corrigée. Vos points de réputation sont le nombre plus court affiché dans **Market** (l'onglet du marché des pilotes), sous **REPUTATION**.

Dans un champ de texte, les flèches déplacent le curseur de saisie, comme il se doit. Le focus cesse de voyager tant que vous n'avez pas quitté le champ.

**Ctrl +** et **Ctrl -** changent la taille de l'interface, **Ctrl 0** la remet à 100 %.

Rien de tout cela ne dépend du réglage manette dans **Settings** (l'onglet des réglages). Le clavier fonctionne que celui-ci soit sur **On** ou sur **Off**.

## Une manette ou un volant

Activez-la dans **Settings** → **Controller / wheel** → **Controller control** → **On**. Les affectations par défaut sont celles que promet le sous-titre : *Navigate the app with the D-pad or stick; A to select, B to go back, LB/RB switch tabs.* Le stick gauche déplace le focus au même titre que la croix directionnelle, et maintenir une direction la répète.

**Select / confirm** clique ce sur quoi se trouve le cadre. Sur un champ de texte, il ne clique rien : le champ est simplement l'endroit où vous êtes, et ce que vous tapez y entre.

**Back** clique le bouton de retour de l'écran quand il y en a un, et se comporte comme **Échap** quand il n'y en a pas, ce qui ferme un panneau ou une boîte de dialogue.

Tout ce que vous avez branché fonctionne en même temps. Un volant, un boîtier de boutons et une manette naviguent tous à la fois, chacun avec ses propres affectations : il n'y a pas d'appareil actif à désigner et rien à basculer. Un appareil réaffecté est marqué **custom** dans **Detected devices**, et **Reset to defaults** ne touche que celui qui est sélectionné dans cette liste.

Cette liste est aussi l'outil de diagnostic. Chaque ligne affiche à droite ce que vous êtes en train de presser sur cet appareil, en direct — **Button 3**, ou **Axis 9 (-0.71)**. Appuyez sur un bouton et regardez : si rien n'apparaît là, c'est que l'application ne reçoit pas du tout cet appareil et que réaffecter n'y changera rien. La croix directionnelle d'un volant arrive le plus souvent sous forme d'axe plutôt que de boutons, ce qui explique que l'étiquette indique parfois **Axis** ; elle est acceptée comme affectation exactement comme un bouton.

Une liste vide ne veut pas dire que l'appareil est cassé, et l'application le dit : *No device detected yet. Press a button on your controller or wheel with this window in front: the browser does not reveal a device until you do.*

## Écrans longs et listes déroulantes

Deux flèches se tiennent contre le bord droit de l'application. Elles n'apparaissent que s'il y a de quoi défiler, s'éteignent à chaque extrémité, et chaque appui avance d'un peu moins d'un écran pour que vous gardiez vos repères. Elles sont là pour un pointeur — laser de casque ou souris — et ne sont pas des arrêts pour le focus : au clavier ou à la manette, on fait défiler en déplaçant le focus, ce qui va plus vite.

Les listes déroulantes sont dessinées à l'intérieur de la fenêtre, comme une liste de boutons ordinaires à grandes lignes : le focus les parcourt comme n'importe quoi d'autre et un laser peut les atteindre. Une liste s'ouvre déjà déroulée sur la valeur que vous avez, ce qui compte sur les longues, comme l'année de naissance quand vous créez votre pilote.

## Pointer dans le casque

Le panneau se vise de deux façons et vous ne choisissez pas entre elles. Bougez une manette et son laser prend la main. Laissez les manettes tranquilles une seconde ou deux — ce qui arrive dès que vous avez les deux mains sur un volant — et la visée passe à l'endroit que vous regardez, marqué par un anneau sur le panneau.

**Le clic est une touche. Ce n'est jamais la gâchette seule, et ce n'est jamais le fait de fixer quelque chose assez longtemps.** Cette touche, c'est **VR confirm key**, dans le bloc sous **Play**, et elle démarre sur **M**. Cette seule touche clique dans les deux modes de visée, et c'est pour cela qu'il n'y a qu'un seul geste à apprendre.

Donc quand le marqueur vous suit sur le panneau et que valider ne fait rien, descendez cette liste :

- **Regardez le marqueur lui-même.** Il change à l'instant où la touche est enregistrée : l'anneau se remplit. S'il ne change jamais, la touche n'arrive pas jusqu'à l'application et le problème est celui du choix de la touche. S'il change et que rien ne se passe, le clic est bien parti et il n'y avait rien de cliquable dessous.
- **Vérifiez de quelle touche il s'agit.** **VR confirm key** affiche celle en cours. Si vous venez de la changer, elle s'applique au prochain lancement du jeu et non tout de suite, et la ligne en dessous le dit.
- **Vous n'avez pas besoin de cliquer d'abord dans l'application.** La touche est lue pendant qu'Automobilista 2 garde le focus — c'est tout l'intérêt d'être une touche. C'est aussi pour cela qu'une touche dont le jeu se sert déclenche les deux choses à la fois, et que l'application vous avertit quand vous en choisissez une : **{key} also confirms in AMS2. Pressing it will probably do something besides the click.**
- **La gâchette seule ne clique pas le panneau SteamVR.** Le jeu y possède la gâchette. Servez-vous de la touche.
- **En piste, rien ne clique.** Le panneau est retiré tant que vous roulez et rien ne le fait revenir : c'est une règle, pas une panne.

Le stick d'une manette fait défiler la liste que vous pointez.

## Taper sans toucher un clavier

Cliquez dans un champ de texte avec le pointeur du casque et un clavier s'ouvre en bas de l'application : lettres, chiffres, **⇧** pour une seule majuscule, **⌫**, plus **space**, **clear** et **done**. Le champ dans lequel vous tapez est encadré en couleur, car avec l'application en arrière-plan aucun curseur clignotant ne vous dit où partent les lettres. Il n'y a ni Ñ ni accents, exprès — moins de touches, c'est moins d'endroits où rater sa visée. Servez-vous-en pour votre nom de pilote, un nom d'équipe, un nom de profil ou la recherche de livrées.

Il n'est armé que pour les lancements **SteamVR** et **Oculus VR**, pas pour **Choose in Steam**.

Sur le bureau, il n'y a pas de clavier à l'écran et il n'en faut pas : un vrai clavier tape dans le champ où se trouve le focus.

## Passer de l'application au jeu

C'est la bascule pour laquelle la plupart des gens attrapent Alt+Tab, et l'application la fait pour vous.

**Auto-switch focus**, dans **Settings** → **App preferences**, est le réglage. Sur **Automatic**, sa valeur livrée, les deux échangent leur place à quatre moments : quand Automobilista 2 finit de charger et atteint son propre menu principal après **Play**, l'application passe devant ; quand vous lancez une course, l'application se réduit et vous laisse devant le jeu ; quand vous abandonnez une course pour revenir au menu, elle revient ; et quand votre course a été arbitrée, elle revient avec **Results** ouvert.

Ce dernier point mérite une deuxième lecture. Franchir la ligne d'arrivée n'est pas quitter la course. L'application attend que le jeu soit revenu à son propre menu principal avant de passer devant, parce qu'atterrir par-dessus une session dont vous devez encore sortir n'aiderait personne. Sortez et elle apparaît.

Elle revient dans l'état de fenêtre que vous avez choisi en dernier. Les boutons en haut à droite — **Minimize**, **Windowed mode**, **Fullscreen**, **Close** — règlent une préférence plutôt qu'un coup unique : laissez l'application en fenêtre et elle revient en fenêtre, au même endroit et à la même taille, course après course.

Quand la bascule ne se fait pas, c'est l'une de ces raisons, et chacune d'elles est visible quelque part à l'écran :

- **Auto-switch focus** est sur **Manual** : *Turn off to manage the window yourself with the controls at the top right.* Les fenêtres sont alors à vous, par choix.
- Vous êtes en VR avec **VR overlay panel** activé. L'application ne prend délibérément pas le focus dans ce cas : le retirer au jeu en VR peut bloquer son chargement, et le panneau est devant vous de toute façon. Servez-vous du panneau, ou désactivez-le et un lancement VR se comporte exactement comme un lancement à plat.
- Automobilista 2 ne tourne pas en fenêtre sans bordure. En mode gestion, l'application recouvre la fenêtre du jeu, et une fenêtre que le jeu possède en exclusivité ne peut pas être recouverte : le focus fait des allers-retours entre les deux au lieu de se poser. L'assistant de premier démarrage le vérifie et indique **Borderless is enabled** ou **AMS2 is not in borderless mode**, avec **Fix it for me**.
- **Race simulation (debug)** est activé. Il n'y a rien à piloter, l'application reste donc où elle est et l'écran d'attente affiche **Simulating race…**.
- Le bandeau ambre **Shared Memory disabled in AMS2** est affiché. L'application ne voit pas ce que fait le jeu, elle ne peut donc pas savoir quand vous revenez au menu — et la course n'est de toute façon pas arbitrée. Corrigez cela d'abord : *Enable it in AMS2: Options → System → Shared Memory = "Project CARS 2", then restart the game.*

Il y a un moment où il ne faut surtout pas basculer à la main. Tant que l'avertissement de préparation est affiché, le mod parcourt les menus du jeu et y écrit votre course, et le jeu ne peut pas distinguer vos entrées des siennes : *Don't Alt+Tab by hand either. The app steps aside on its own and comes back when the race is over.* Attendez **ALL SET**.

## Si quelque chose cloche

- **« La bascule automatique ne fait rien et je dois faire Alt+Tab à chaque fois »** — passez en revue les cinq causes ci-dessus dans l'ordre : **Auto-switch focus** sur **Automatic**, la fenêtre sans bordure dans AMS2, et, en VR, l'état de **VR overlay panel**, qui suspend la bascule volontairement.
- **« Elle revient par-dessus tout et je veux une fenêtre »** — appuyez une fois sur le bouton de fenêtre en haut à droite. Ce choix est retenu, et la bascule automatique le respecte ensuite.
- **« L'application met une éternité à revenir après une course »** — elle attend le menu principal du jeu. Sortez de la session dans Automobilista 2 et elle apparaît.
- **« Mon volant n'est pas dans Detected devices »** — appuyez sur un de ses boutons avec la fenêtre de l'application devant. Rien n'est listé tant que vous ne l'avez pas fait, et cela vient du moteur de navigateur en dessous, pas du mod.
- **« Le focus bouge mais Select ne fait rien »** — si le cadre est sur un champ de texte, c'est normal : c'est un endroit où taper, pas un bouton. Ailleurs, vérifiez à quoi **Select / confirm** est affecté pour cet appareil.
- **« Le focus dérive tout seul sans que je touche à quoi que ce soit »** — un axe repose à l'endroit qu'attend une affectation. La première lecture de chaque axe est prise pour sa position de repos, donc une pédale enfoncée à l'ouverture de l'application reste mal calibrée jusqu'à ce que vous débranchiez et rebranchiez l'appareil. Faites **Reset to defaults** pour cet appareil, puis réaffectez.
- **« Les flèches refusent d'aller sur les onglets »** — c'est délibéré. Servez-vous de **Q** et **E**, ou des gâchettes supérieures.
- **« Je vois le point du regard mais valider ne fait rien »** — le clic est la **VR confirm key**, qui démarre sur **M**, et l'anneau se remplit quand elle est enregistrée. Si vous avez changé la touche, elle ne s'applique qu'à partir du lancement suivant. La gâchette seule ne clique pas le panneau SteamVR.
- **« Le marqueur ne suit pas mes yeux »** — une manette est éveillée et garde la visée tant qu'elle est suivie. Laissez-la immobile et hors de vue une seconde ou deux et la visée revient au regard.
- **« Le point disparaît quand je détourne le regard du panneau »** — il se masque environ une seconde après que votre regard l'a quitté et revient aussitôt que vous regardez de nouveau le panneau.
- **« Les clics atterrissent à côté de ce que je pointe »** — c'est l'image du panneau qui a vieilli, pas le pointeur qui se comporte mal. Fermez et relancez depuis **Play**.

## Voir aussi

- [Jouer en VR](FR-Playing-In-VR)
- [Dépannage de la VR](FR-VR-Troubleshooting)
- [**Settings**](FR-Settings)
- [Réglages AMS2 obligatoires](FR-Required-AMS2-Settings)
- [Se raccrocher à AMS2](FR-Linking-With-AMS2)
- [Lire vos résultats](FR-Reading-Your-Results)
- [Dépannage](FR-Troubleshooting)

---

[English](Navigating-Without-A-Mouse) · [Español](ES-Navigating-Without-A-Mouse) · [Português](PT-Navigating-Without-A-Mouse) · [Italiano](IT-Navigating-Without-A-Mouse) · [Deutsch](DE-Navigating-Without-A-Mouse) · **Français** · [Русский](RU-Navigating-Without-A-Mouse) · [한국어](KO-Navigating-Without-A-Mouse)

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
