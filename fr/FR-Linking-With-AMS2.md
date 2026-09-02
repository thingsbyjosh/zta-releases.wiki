# Se raccrocher à AMS2

Zero to Apex tourne à l'intérieur d'Automobilista 2. Tant que les deux ne sont pas raccrochés, vous n'avez que l'écran **Play** et rien d'autre : ni onglets, ni carrière. L'application établit ce lien elle-même, à chaque fois, depuis le bouton **Play**.

## C'est l'application qui doit lancer le jeu

Appuyez sur **Play** et le bouton rend compte de chaque étape au fur et à mesure : **Launching AMS2…**, **Waiting for AMS2…**, **Linking with AMS2…**, **Connecting…**. Derrière ces mots, l'application pose son fichier de surcouche dans votre dossier Automobilista 2, lance le jeu via Steam, attend qu'il apparaisse, puis reste en conversation avec lui aussi longtemps que vous jouez.

L'ordre est tout l'enjeu, et l'application le dit elle-même quand elle doit relancer le jeu pour vous : **AMS2 is already open. Windows only reads the overlay file when the game starts, so it has to be restarted. Any race in progress will be lost.** Un jeu déjà en cours ne peut pas être rejoint après coup. Il n'y a pas de seconde porte d'entrée.

Sous le bouton, **Game launch mode** décide de la façon dont le jeu démarre : **Flat** (écran plat) ou **VR**. Choisir **VR** déplie en dessous la liste des runtimes — **SteamVR**, **Oculus VR**, **Choose in Steam** — ainsi que les réglages du panneau dans le casque.

## Lancer AMS2 vous-même ne raccroche rien, et aucun réglage n'y change quoi que ce soit

Ce fichier, c'est `dinput8.dll`, et il se pose à côté de l'exécutable du jeu. L'application l'y copie quand vous appuyez sur **Play** et le retire quand vous fermez l'application ; si l'application a été tuée plutôt que fermée, la copie restée sur place est nettoyée à l'ouverture suivante. Sans ce fichier, lancer Automobilista 2 depuis Steam, depuis un raccourci du bureau ou depuis le dossier du jeu vous donne un AMS2 ordinaire : pas de carrière, pas de grilles à vous, aucun résultat enregistré. Aucun réglage n'y change rien. Passez toujours par **Play**.

Deux effets secondaires de ce ménage méritent d'être connus. Si vous aviez déjà votre propre `dinput8.dll` venant d'un autre mod, le vôtre est mis de côté avant que le nôtre n'arrive et remis en place quand le nôtre repart : les deux ne s'écrasent jamais. Et comme Windows n'autorise pas l'application à supprimer un fichier que le jeu garde ouvert, fermer l'application alors qu'AMS2 tourne encore la fait attendre que le jeu se termine. Cette attente expire au bout d'une demi-minute environ. Si le jeu lui survit, le fichier reste où il est jusqu'à la prochaine ouverture de l'application — et dans cet intervalle, lancer AMS2 vous-même charge bel et bien le mod, sans aucune application à qui parler.

Il existe un cas où l'application rejoint délibérément un jeu qu'elle n'a pas lancé. Fermez l'application et laissez AMS2 tourner : le mod est toujours chargé dans le jeu, et rouvrir l'application la raccroche directement. C'est la seule chose que veut dire la ligne sous le bouton, **Start AMS2 or press Play to link up.** À froid, avec un dossier de jeu propre, lancer AMS2 vous-même ne raccroche rien du tout.

## Ce que veut dire chaque état de l'écran Play

| Ce qu'affiche l'écran | Ce qui se passe | Que faire |
|---|---|---|
| **Play** | Rien n'est encore raccroché pour cette session. | Choisissez un emplacement de carrière, puis appuyez. |
| **Launching AMS2…** → **Waiting for AMS2…** → **Linking with AMS2…** → **Connecting…** | La séquence normale. | Attendez. Au premier lancement, le bouton reste grisé jusqu'à la fin. |
| **Reconnect** | Vous étiez raccroché et le lien est tombé. | Appuyez. Si le jeu a disparu, il est relancé. |
| **AMS2 has closed. Press Reconnect to launch it again.** | Le processus du jeu n'est plus là. | Appuyez sur **Reconnect**. |
| **AMS2 is running but not linked to the app.** | Le jeu est vivant mais n'a pas encore répondu. | Lisez le paragraphe suivant avant d'appuyer sur quoi que ce soit. |
| **AMS2 didn't start in time.** | Le jeu n'est pas apparu dans le délai d'attente. | Voir plus bas. Ce n'est pas définitif. |

L'état **not linked** mérite de la prudence, parce qu'il apparaît pendant des lancements parfaitement normaux. L'application décide que le jeu n'est pas raccroché une dizaine de secondes après l'apparition du processus sans réponse, et Automobilista 2 met bien plus longtemps que cela à atteindre son menu principal. Le voir alors que le jeu en est encore à ses écrans de chargement ne signifie rien de mauvais. Laissez faire : dès que le jeu répond, l'écran bascule tout seul sur l'application. Ne le prenez au sérieux que si AMS2 est resté un moment sur son propre menu principal.

Ce message se termine encore par *Press Link to attach*. Il n'y a plus de bouton Link ; le bouton en dessous affiche **Restart AMS2**, et l'appuyer se fait volontairement en deux temps. Le premier appui se contente de s'expliquer — **AMS2 is already open. Windows only reads the overlay file when the game starts, so it has to be restarted. Any race in progress will be lost.** — et devient **Yes, close and restart**. Rien ne se ferme tant que vous n'avez pas appuyé sur ce second bouton.

## « AMS2 didn't start in time »

L'application laisse au jeu environ deux minutes pour apparaître avant d'afficher cela. Cela veut dire que le jeu n'est jamais apparu, donc ce n'est pas une histoire de fichiers du mod : un logiciel de sécurité qui les retient arrête l'application plus tôt, sur **Launching AMS2…**, et le jeu n'est même pas sollicité. Les causes habituelles sont toutes du côté de Steam :

- Steam met le jeu à jour, ou compile des shaders. Le premier lancement après un correctif d'AMS2 est le plus lent.
- Le mode de lancement est réglé sur **Choose in Steam** : Steam a donc ouvert son propre sélecteur de lancement et attend votre réponse. L'application ne peut pas répondre à votre place.
- Le lancement a été annulé ou écarté dans Steam pendant que l'application continuait de compter.
- Le jeu est sur un disque lent et démarrait à froid.

Ce message ne met pas fin à la tentative. L'application continue d'écouter après l'avoir affiché : si AMS2 est encore en train de charger, ne faites rien, et quand le jeu finit par répondre, l'application s'ouvre d'elle-même.

N'appuyez pas de nouveau sur **Play** pour hâter les choses. Avec AMS2 déjà en cours, **Play** ferme le jeu et le relance depuis le début, et ici il le fait sans demander, parce que la confirmation n'existe que dans l'état **not linked**. Vous jetteriez le chargement que vous avez déjà payé.

## Quand le lien est bloqué plutôt que lent

Deux choses arrêtent un lancement avant même que le jeu ne s'ouvre, et elles ne se ressemblent en rien.

La première n'a aucun message. L'application doit faire entrer `dinput8.dll` dans votre dossier de jeu avant de lancer quoi que ce soit ; si cette étape échoue, le bouton reste sur **Launching AMS2…** et Steam n'est jamais appelé. Rien d'autre ne change à l'écran : un bouton qui affiche **Launching AMS2…** depuis une minute sans qu'aucune fenêtre Steam n'apparaisse est donc le symptôme. Un logiciel de sécurité qui met ce fichier en quarantaine en est la cause habituelle : relancez l'application, puis regardez dans la Sécurité Windows, sous Protection contre les virus et menaces, dans l'historique de protection, si quelque chose à nous a été mis en quarantaine ; si c'est le cas, réinstallez depuis la version officielle et signalez le fichier à votre éditeur de sécurité comme faux positif. L'autre cause, c'est AMS2 qui refuse de se fermer après que vous avez confirmé un redémarrage, car l'application ne peut pas écraser un fichier que le jeu retient — elle attend une quinzaine de secondes que le jeu s'en aille, puis s'arrête là. Fermez le jeu depuis Windows et appuyez de nouveau sur **Play**. Dans les deux cas, l'échec est consigné dans le journal d'assistance.

La seconde est un panneau. **AMS2 version not supported** est la barrière de compatibilité : il remplace entièrement les emplacements de carrière et le bouton, et arrête le lancement avant que le jeu ne soit touché — *Running on an unvalidated build can crash the game.* Il nomme votre version et celles contre lesquelles cette version du mod a été validée, et propose **Check for a mod update** — en général la bonne réponse, puisqu'un correctif d'AMS2 est normalement suivi d'une mise à jour du mod — ou **Continue anyway (at your own risk)**, qui lance malgré tout.

Si vous prenez ce risque et que le jeu se révèle être une version que le mod ne connaît pas, vous arrivez dans l'application avec tout de lisible et rien de lançable. Le panneau **Session** du **Hub** le dit en entier : **Safe mode: this AMS2 build is not supported; game actions are disabled.** Il n'apparaît jamais sur l'écran Play, puisqu'à ce moment-là vous êtes déjà dans l'application.

## Une fois raccroché

Les onglets, votre solde et votre nom apparaissent en haut. Le panneau **Session** du **Hub** affiche la pastille **Connected** et la ligne **AMS2 is running and attached. Switch to the game window to drive.**

Quand AMS2 atteint son menu principal, l'application revient au premier plan, dans le mode de fenêtre où vous l'aviez laissée. C'est **Auto-switch focus**, sous **App preferences** dans **Settings**, réglé sur **Automatic** ; passez-le sur **Manual** et vous gérez les fenêtres vous-même. En VR, avec le panneau du casque activé, l'application s'abstient délibérément de voler le focus, parce que retirer le focus au jeu peut y bloquer le chargement.

Une chose est mal étiquetée dans cette barre du haut. Sous votre nom figure **REP** suivi d'un nombre à quatre chiffres. Ce nombre est votre **Rating**, pas vos points de réputation — c'est le chiffre qu'affiche le panneau **Rating** du **Hub**, et vous pouvez mettre les deux côte à côte pour le vérifier. L'étiquette est mal placée et sera corrigée ; d'ici là, lisez ce coin comme votre Rating. Vos points de réputation sont le nombre à deux ou trois chiffres du **Market**, sous **REPUTATION**.

Deux bandeaux peuvent apparaître en haut une fois le lien établi, et tous deux concernent le lien plutôt que votre carrière. **Shared Memory disabled in AMS2** signifie que le mod ne peut pas lire vos résultats du tout, et le bandeau porte la solution exacte. **The grids on track are out of date** signifie que des pilotes ont changé de baquet depuis le démarrage du jeu ; comme AMS2 ne lit les grilles qu'à son lancement, le bandeau propose **Restart AMS2 now**, qui ferme et relance le jeu pour vous, et **Dismiss** si vous préférez courir avec les anciennes compositions.

Fermer l'application alors que le jeu est ouvert demande **Close AMS2 too?**, avec **Close both**, **App only** et **Cancel**.

## Si quelque chose cloche

- **« Il dit qu'AMS2 tourne mais n'est pas raccroché, et le jeu en est encore à l'écran de chargement »** — c'est l'application qui n'a pas encore eu de nouvelles du jeu. Attendez qu'AMS2 soit vraiment sur son menu principal avant d'y croire, et n'appuyez pas sur **Restart AMS2** entre-temps.
- **« On me dit d'appuyer sur Link et il n'y a pas de bouton Link »** — le texte n'est plus à jour. Le bouton sous cette ligne est **Restart AMS2**, et il demande confirmation avant de fermer quoi que ce soit.
- **« J'ai lancé le jeu depuis Steam et l'application ne s'est jamais connectée »** — c'est l'application qui doit lancer le jeu. `dinput8.dll` entre dans votre dossier de jeu quand vous appuyez sur **Play**, et Windows ne le lit qu'au démarrage du jeu, jamais après. Fermez AMS2 et appuyez sur **Play**.
- **« Ça a expiré, et pourtant j'avais coupé l'antivirus et tout le reste »** — **AMS2 didn't start in time.** ne concerne pas les fichiers du mod : cela veut dire que Steam n'a pas réussi à faire démarrer le jeu en deux minutes. Steam occupé, un sélecteur de lancement qui attend une réponse, ou un lancement annulé. Laissez l'application ouverte et n'appuyez pas de nouveau sur **Play** : elle se raccroche toute seule quand le jeu finit par répondre.
- **« Ça reste bloqué sur Connecting… indéfiniment »** — cela ne dure pas longtemps. En quelques secondes, cela devient soit **AMS2 has closed. Press Reconnect to launch it again.**, soit **AMS2 is running but not linked to the app.**, et chacun a sa ligne dans le tableau ci-dessus. Si cela reste vraiment là, c'est que le jeu répond lentement plutôt que pas du tout — en VR surtout, où le moteur peut mettre une quinzaine de secondes de plus à répondre.
- **« Deux copies du jeu étaient ouvertes et aucune ne s'est raccrochée »** — une seule partie à la fois peut détenir le lien, et l'application parle à la copie qui l'a réclamé la première. L'autre tourne sans aucun lien. Fermez toutes les copies d'AMS2, puis appuyez une seule fois sur **Play**.
- **« Play ne fait rien et le bouton reste grisé »** — s'il affiche encore **Play**, aucune carrière n'est sélectionnée, et la ligne en dessous indique **Pick a career, or create one, to start**. S'il affiche **Launching AMS2…** et que Steam ne s'ouvre jamais, `dinput8.dll` n'a pas pu être mis en place — soit quelque chose l'a mis en quarantaine, soit AMS2 refusait de se fermer. Voir la section ci-dessus.
- **« Ça marchait hier et aujourd'hui ça refuse de se raccrocher »** — si AMS2 s'est mis à jour dans la nuit, vous obtenez **AMS2 version not supported** au lieu d'un lien. Utilisez **Check for a mod update**.
- **« L'application ne trouve pas mon jeu »** — le dossier du jeu se choisit une fois, dans l'assistant de premier démarrage, sous **Finding Automobilista 2** → **Game installation**. La détection lit la liste des bibliothèques de Steam, le jeu peut donc être sur n'importe quel disque, mais seulement si Steam lui-même a été installé là où Steam s'installe. Sinon vous obtenez **Not found** et vous désignez le dossier avec **Choose folder…**.
- **« Je dois envoyer ça à quelqu'un »** — **Settings** → **Support** → **View log** ouvre le dossier contenant les deux fichiers à joindre. Chaque tentative de lancement, chaque chemin trouvé ou non trouvé par l'application et chaque lien tombé y sont écrits.

## Voir aussi

- [Installation](FR-Installing)
- [Configuration requise et compatibilité](FR-Requirements-And-Compatibility)
- [Réglages AMS2 obligatoires](FR-Required-AMS2-Settings)
- [Jouer en VR](FR-Playing-In-VR)
- [Dépannage de la VR](FR-VR-Troubleshooting)
- [Dépannage](FR-Troubleshooting)
- [Signaler un bug](FR-Reporting-A-Bug)
- [Glossaire](FR-Glossary)

---

[English](Linking-With-AMS2) · [Español](ES-Linking-With-AMS2) · [Português](PT-Linking-With-AMS2) · [Italiano](IT-Linking-With-AMS2) · [Deutsch](DE-Linking-With-AMS2) · **Français** · [Русский](RU-Linking-With-AMS2) · [한국어](KO-Linking-With-AMS2)

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
