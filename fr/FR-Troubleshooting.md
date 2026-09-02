# Dépannage

Les problèmes que les joueurs signalent réellement, ce qu'est chacun d'eux, et quoi faire. Quand une autre page traite un sujet en entier, celle-ci le nomme et vous y envoie.

## Commencez par le journal

**Settings** → **Support** → **View log** ouvre `%LOCALAPPDATA%\ZeroToApex\logs`. Deux fichiers y vivent, `zta_support.log` et `zta_engine.log`, et un signalement les veut tous les deux.

Tout y est : chaque tentative de lancement, chaque dossier trouvé ou manquant au démarrage, chaque course arbitrée, chaque achat, chaque changement de difficulté, et chaque ordre envoyé au jeu que celui-ci a refusé, avec la raison écrite en toutes lettres. Une ligne est inscrite quand vous ouvrez la course d'étalonnage, la boutique de cartes, l'avant-course d'un événement, la création de pilote, une négociation, vos résultats ou le passage à la saison suivante : une panne peut donc être replacée dans le déroulé. Les erreurs internes de l'application y vont aussi, jusqu'à trente par session, au-delà desquelles le journal indique qu'il a cessé de les enregistrer. Une photo qui ne charge pas y laisse le chemin exact qui a échoué.

Lisez-le avant d'écrire quoi que ce soit. Plusieurs pannes y nomment elles-mêmes leur solution, en clair : quel pack de livrées a fait jeter votre grille, quel programme est posé sur le moteur de rendu du jeu, quels réglages de course ne sont pas passés. La moitié de cette page se termine par « lisez le journal », parce que le journal connaît des causes que l'écran ne peut pas montrer. [Signaler un bug](FR-Reporting-A-Bug) dit ce qu'il faut envoyer d'autre.

Notez bien le chemin du dossier. C'est celui qui compte les jours où l'application ne va jamais assez loin pour atteindre **Settings** (l'onglet des réglages).

## L'application elle-même

**Something went wrong** — *The app hit an unexpected error. It has been recorded in the support log (Settings, Support section). Restarting usually fixes it.* — avec un bouton **Restart the app**. C'est un écran qui n'a pas réussi à se dessiner, rattrapé pour que l'application ne devienne pas blanche et muette à la place. Sur une panne très précoce, le texte apparaît en anglais même avec l'application réglée en espagnol.

Une application qui **se ferme toute seule sans aucune boîte d'erreur**, toujours au même endroit, est une autre bête, et c'est à la création de pilote qu'elle est le plus souvent signalée. Celle-là n'est pas résolue. Ce qui l'est, c'est le silence : quand la partie native de l'application meurt, elle écrit tout le détail technique dans `app_panic.log`, dans le dossier des journaux, et laisse un renvoi dans le journal d'assistance en tombant. Si c'est votre cas, lancez la version actuelle une fois, laissez-la se fermer, et envoyez ce fichier. C'est toute l'enquête.

La fenêtre rouvre là où vous l'avez laissée, sur l'écran où vous l'avez laissée, à la taille où vous l'avez laissée, et se rabat sur un écran branché si celui-là a disparu. Une application qui « ne s'est pas ouverte » est donc parfois une application ouverte sur un écran que vous ne regardiez pas.

## Entrer dans le jeu

Le lien se fait par **Play** et par rien d'autre. [Se raccrocher à AMS2](FR-Linking-With-AMS2) détaille toute la séquence. Voici les cinq façons dont cela tourne mal.

**AMS2 didn't start in time.** L'application attend environ deux minutes que le jeu apparaisse. L'antivirus n'est pas la cause de celui-là — un antivirus vous donne un autre panneau, plus bas. Les causes sont une mise à jour de Steam, une recompilation de shaders après un correctif d'AMS2, un disque froid et lent, ou le sélecteur de lancement de Steam resté ouvert en attente d'une réponse. Le message ne met pas non plus fin à la tentative : l'application continue d'écouter, donc si le jeu charge encore, laissez faire et l'application s'ouvre d'elle-même quand le jeu répond.

**Elle reste sur Connecting…, ou dit qu'elle n'est pas raccrochée.** Le lien est une conversation, et elle peut être lente, refusée, ou déjà prise. Lente est le cas courant. **AMS2 is running but not linked to the app. Press Link to attach.** apparaît après une poignée de secondes sans réponse, et Automobilista 2 met bien plus longtemps que cela à atteindre son menu principal : voir ce message par-dessus les écrans de chargement du jeu ne signifie donc rien de mauvais. En VR, le moteur peut mettre une quinzaine de secondes de plus encore. Laissez faire : l'application passe devant dès que le jeu répond, et elle se reconnecte toute seule si le lien tombe plus tard. Ne le prenez au sérieux que si AMS2 est resté un moment sur son propre menu principal.

Le refus a une cause qui mérite d'être connue : une seule copie du jeu peut tenir le lien. Un second Automobilista 2 déjà lancé avec le mod l'occupe, et le nouveau n'a personne à qui parler. Fermez toutes les copies et appuyez une fois sur **Play**. Rouvrir ou recharger l'application est sans danger en revanche — la nouvelle connexion remplace l'ancienne au lieu de faire la queue derrière elle — et chaque connexion est inscrite dans le journal d'assistance au moment où elle est établie.

**AMS2 bridge could not start.** Un logiciel de sécurité a pris les fichiers du mod. Le panneau énumère trois étapes dans l'ordre : **Open Windows Security > Virus & threat protection > Protection history and check whether Zero to Apex was quarantined.**, **Reinstall only from the official GitHub release, then verify the release SHA-256.**, et **If it was blocked, submit the file to your security provider as a false positive.** La ligne au-dessus nomme ce qui manquait — **The required Zero to Apex DLL is missing.**, **The Zero to Apex DLL is invalid or damaged.**, **Windows denied access while the AMS2 bridge was starting.**, et une douzaine d'autres. Recopiez cette ligne dans votre signalement ; c'est ce qui distingue un fichier supprimé d'un problème de permissions. La section suivante traite des exclusions.

**AMS2 version not supported.** Votre jeu a été mis à jour et le mod n'a pas encore suivi. **Check for a mod update** est normalement la réponse. **Continue anyway (at your own risk)** joue malgré tout, et si le mod ne peut pas s'accrocher à cette version, vous arrivez dans l'application avec **Safe mode: this AMS2 build is not supported; game actions are disabled.**

**Rien ne se raccroche avec trois écrans.** Le triple écran est pris en charge. Quand le mod parcourt les menus du jeu, il mesure la bande dans laquelle le jeu dessine réellement son menu : les bords noirs et les rapports d'image inhabituels sont donc gérés, et il retient ce qu'il a mesuré pour la fois suivante. Ce qui coince les configurations à trois écrans, c'est le réglage derrière : elles sont en général laissées dans un mode plein écran, et l'étape **Display requirement** de l'assistant ne passe au vert que si elle lit une fenêtre sans bordure. **Fix it for me** règle cela le jeu fermé, en conservant d'abord une copie de votre configuration d'affichage. Voir [Réglages AMS2 obligatoires](FR-Required-AMS2-Settings).

## Antivirus : est-ce sans risque, et qu'est-ce que j'exclus

Deux choses dans cette application appellent une détection, et aucune des deux n'est un verdict sur ce qu'elle contient. Ses fichiers sont tout neufs à chaque version et presque personne ne les a encore exécutés, ce qui suffit à un antivirus qui note à la réputation. Et pour entrer dans le jeu, elle pose un fichier nommé `dinput8.dll` dans votre dossier Automobilista 2 avant le lancement — un dossier de mod qui écrit dans un dossier de jeu, soit exactement la silhouette qu'un antivirus est fait pour remarquer. Les verdicts bougent aussi sans que personne ne touche au code : une version déclarée propre peut être signalée un mois plus tard par un moteur et par aucun autre.

Vérifiez avant d'exclure. Lisez l'historique de protection dans la Sécurité Windows pour voir ce qui a été pris et sous quel nom, puis comparez le SHA-256 de l'installateur à la liste publiée avec cette version. Si l'empreinte ne correspond pas, supprimez le fichier et retéléchargez-le depuis la page officielle des versions — c'est cette vérification qui vous dit que personne n'a substitué le fichier en chemin. Si elle correspond, signalez la détection à votre éditeur comme faux positif, et envoyez-nous la formulation exacte et le nom du moteur.

C'est seulement alors qu'une exception vaut la peine, et trois dossiers couvrent tout ce à quoi l'application touche :

| Dossier | Ce qu'il contient |
|---|---|
| Le dossier où vous avez installé l'application | L'application et les fichiers livrés avec elle |
| `%LOCALAPPDATA%\ZeroToApex` | Vos carrières, vos réglages, les images générées et les journaux |
| Votre dossier Automobilista 2 | L'unique fichier supplémentaire qui y séjourne pendant que vous jouez, et les grilles d'IA |

Excluez ces dossiers, pas un disque entier. Restaurez ce qui est déjà en quarantaine avant de lancer, car un fichier mis en quarantaine puis partiellement remis en place est la cause habituelle de l'erreur d'outil d'extraction endommagé ci-dessous. [Installation](FR-Installing) traite le reste.

## L'étape des images au premier démarrage

**Generation failed:** suivi d'une raison. Trois de ces raisons sont nommées, et chacune demande sa propre solution.

| Ce qui s'affiche | Que faire |
|---|---|
| **The extraction tool needs the .NET Runtime for 64-bit Windows** | Installez le .NET Runtime, en prenant la version x64, puis **Retry**. |
| **Not enough temporary disk space (~10 GB needed during generation).** | Libérez de la place sur le disque où Windows garde ses fichiers temporaires — en général votre disque système, pas celui qui héberge le jeu. |
| **The extraction tool that ships with the app (PCarsTools.exe) is damaged, so it cannot start.** | Réinstallez et autorisez le dossier d'installation dans votre antivirus. Une installation interrompue ou un fichier mis en quarantaine produit cela. |

Rien de tout cela n'est fatal. Vous pouvez sauter l'étape et jouer avec des photos génériques, et **Settings** → **Game assets** → **Regenerate** fait le travail plus tard. Il garde ce qui existe déjà et ne fabrique que ce qui manque : une nouvelle tentative ne recoûte donc pas trois à six minutes.

## Pendant la préparation de la course

Appuyer sur **Race** ou **Rent** confie le jeu au mod pour quelques secondes. **Hands off for a few seconds** explique pourquoi : *We're about to walk through Automobilista 2's menus and write your race into Custom Race. The game can't tell our clicks from yours while that happens, so give us a few seconds.* Il demande aussi les deux choses qui cassent réellement une préparation : **Don't touch the mouse, keyboard or wheel until you see ALL SET on screen. One click of yours lands in the same menu and undoes what we just wrote.** et **Don't Alt+Tab by hand either. The app steps aside on its own and comes back when the race is over.**

Cet avis a un décompte et un bouton **Continue**, et il lance la course tout seul quand le décompte s'achève. **Il ne bloque jamais.** Donc si vous êtes assis à le regarder, le lancement est déjà parti et ce qui est bloqué se trouve derrière, dans le jeu : vérifiez qu'AMS2 tourne vraiment, puis lisez les deux paragraphes suivants. **Don't show this again** désactive l'avis définitivement et **Settings** → **Pre-race reminder** le réactive.

**Setting up your race…** est le voile que le mod dessine dans le jeu pendant qu'il écrit. Il pouvait autrefois rester longtemps — quelques secondes sur une machine spacieuse, des minutes sur une machine à la mémoire juste — parce que le mod fouillait toute la mémoire du jeu pour trouver les conteneurs où vivent vos réglages, sur le fil d'exécution même dont le jeu a besoin pour continuer à dessiner. Dessous, tout continuait : les réglages s'appliquaient et la course démarrait, vous ne pouviez simplement pas le voir. Cette fouille a disparu ; le mod prend désormais ces conteneurs du jeu au fur et à mesure qu'il construit chaque course. Sur une version plus ancienne, **Low RAM (experimental)**, en bas de l'écran **Play**, est le même remède et s'applique au lancement suivant : *Turn ON if AMS2 freezes for a long time (and its RAM shoots up) when you hit Race.*

Quand le voile se lève, la pastille au-dessus vous dit comment cela s'est passé. Lisez-la, ne la survolez pas du regard.

| Pastille | Ce qu'elle veut dire |
|---|---|
| **ALL SET** | *Your race is configured. Some of it will not show here until the race loads, so do not worry if something looks wrong: leave it and hit Start.* Prenez-le au pied de la lettre. Plusieurs valeurs n'apparaissent sur l'écran Custom Race qu'une fois la course chargée, et les « corriger » à la main est la façon dont une bonne course devient mauvaise. |
| **CHECK THE SETUP** | *We could not apply everything. Check this before hitting Start:* suivi des groupes qui ne sont pas passés — **RACE**, **RIVALS**, **AI DIFFICULTY**, **WEATHER**, **START TIME**, **START**, **PIT RULES**, **PRACTICE / QUALI**, **CAR**, **TRACK**. **CAR** ou **TRACK** dans cette liste signifie que la course n'est pas celle qu'annonce votre calendrier, et celle-là vaut la peine qu'on en ressorte. |
| **SHARED MEMORY OFF** | *This race will NOT be scored: the mod cannot see it start or finish.* Celui-là l'emporte sur les deux autres, parce que c'est le seul qui rende la course entière inutile. La solution vient avec : *AMS2 > Options > System > Shared Memory = "Project CARS 2", then restart the game*. |

Trois choses font que les réglages ne passent qu'à moitié, et toutes trois donnent l'impression d'un mod défaillant.

**Un préréglage actif dans votre jeu.** Un préréglage filtre la liste des circuits et écrit ses propres règles dans le même écran Custom Race que celui où le mod écrit. Quand l'un est actif, la liste des lieux est courte et deux boutons supplémentaires apparaissent sous la photo du circuit. Coupez le filtre de préréglage avant de lancer depuis l'application. C'est la première chose à vérifier quand une course arrive avec une règle ou un circuit que vous n'avez pas choisis, et cela se cumule avec tout champ réglé sur **Inherited** dans **Settings** → **Race setup**, qui laisse par construction ce que Custom Race contenait en dernier — restes de préréglage compris.

**Des changements faits à la main dans le jeu entre deux lancements.** Si vous avez choisi vous-même une autre voiture ou un autre circuit, ou ouvert l'éditeur d'adversaires, la préparation automatique suivante pouvait autrefois écrire à un endroit que le jeu ne lit jamais : toutes les vérifications au vert, l'écran affichant toujours vos choix manuels, et la mauvaise combinaison qui se charge. Le mod remarque désormais qu'un changement manuel a eu lieu et prend le chemin long plutôt que le raccourci. Ressortir de l'écran de course du jeu puis réappliquer la même course produisait aussi un faux **CHECK THE SETUP** ; cela a disparu également.

**Un lancement VR avec la fenêtre de bureau hors de vue.** Le mod pilote la fenêtre de bureau du jeu. Réduite, cachée ou jamais dessinée, les écritures n'aboutissent qu'à moitié. Gardez le miroir de bureau d'AMS2 à l'écran pendant la préparation. [Dépannage de la VR](FR-VR-Troubleshooting) traite le reste.

Un avertissement n'en est pas un du tout : sur un week-end multiclasse, le jeu reprend la main sur la répartition des adversaires entre les classes, et **RIVALS** est donc censé se relire différemment. Le journal le dit en une ligne calme plutôt que de sonner l'alarme.

## Saccades, gels et images par seconde

Une fenêtre AMS2 figée pendant que l'application travaille derrière, c'est la fouille mémoire ci-dessus. C'est le gros morceau, et il est corrigé.

Les micro-saccades cycliques *pendant que l'application tourne*, disparues dès qu'elle ne tourne plus, ont eu trois causes distinctes et toutes trois sont closes. Le tableau du marché était reconstruit intégralement à chaque rafraîchissement de l'état de l'application — environ toutes les seconde et demie, sur le fil d'exécution du jeu, pendant toute une course — uniquement pour compter une pastille. La navigation automatique dans les menus continuait de chercher à atteindre l'écran Custom Race alors que la course tournait déjà. Et un accrochage qui n'avait pas pu s'installer était retenté à l'intérieur de la boucle de rendu du jeu, ce qui pouvait purement et simplement diviser par deux votre nombre d'images par seconde.

En VR, la cause est en général le panneau du casque. Le panneau rangé, l'application était quand même capturée et copiée image après image pour personne ; sur Oculus, une capture qui ne démarrait pas était retentée chaque seconde sur le fil de rendu du casque ; et une copie périmée des données partagées du jeu laissait le panneau déployé pendant toute une course, à soumettre une fenêtre que personne ne voyait. Les trois sont corrigées, et le panneau suit désormais la réalité : rangé quand la session commence, de retour quand vous revenez au menu.

Les saccades qui arrivent en compagnie d'**autres utilitaires de simulation** sont un autre problème, et le journal est la porte d'entrée. Tout ce qui enveloppe le moteur de rendu du jeu — surcouches de capture et de diffusion, Smooth Motion de NVIDIA, réglages forcés par la NVIDIA App — entre en concurrence avec le panneau que le mod dessine dans le jeu. Quand le mod trouve cet enveloppement au démarrage, il écrit la solution dans le journal d'assistance en nommant le coupable, jusqu'au réglage exact : *NVIDIA App > Graphics > Automobilista 2 > Smooth Motion OFF, then restart the game*. Le même enveloppement est ce qui fait que le voile de chargement et la pastille n'apparaissent jamais du tout : une course qui semble se préparer sans voile et sans pastille relève donc du même constat.

Si votre machine ne peut tout simplement pas déplacer une grille complète, ce n'est pas un défaut et il y a un réglage pour cela : **Settings** → **Performance** → **Most cars on track**, avec **No limit**, **32**, **24**, **20** et **16**. *Bigger grids are trimmed to this number. Smaller ones are left alone, and a multiclass weekend shares the limit between its classes.* Il s'applique au lancement suivant, et la ligne ambre affichée après le changement le dit : **New limit saved. AMS2 reads it when it starts — if the game is open right now, restart it to race with this limit.**

## La course n'a pas compté

Deux règles expliquent la plupart de ces cas.

**Une course est arbitrée par Shared Memory.** Désactivé, le mod ne voit jamais la session commencer ni vous voit franchir la ligne : il n'y a donc ni résultat, ni dotation, ni **XP**, ni points de championnat. Vous l'avez bien courue ; elle n'existe simplement pas. L'application le dit dans un bandeau orange, **Shared Memory disabled in AMS2** — *Without it the mod can't read results or settle your races. Enable it in AMS2: Options → System → Shared Memory = "Project CARS 2", then restart the game.* — et le jeu le dit dans la pastille avant que vous n'appuyiez sur Start. Voir [Réglages AMS2 obligatoires](FR-Required-AMS2-Settings).

**Les résultats attendent que vous quittiez la course.** Franchir la ligne n'ouvre pas **Results** ; quitter la session, oui. Pendant que vous roulez, l'application affiche **Race launched** avec **Waiting for the race to finish…**. Sortez vers le menu principal d'AMS2 et l'application passe devant avec votre résultat. Deux choses sautent cette attente : une course simulée, qui n'a pas de session à quitter, et un jeu qui a cessé de répondre, auquel cas l'application lui laisse quelques secondes puis ouvre le résultat quand même, plutôt que de vous demander de sortir d'une course qui n'existe plus.

**La course qui se termine doit être celle qui a été lancée.** Le mod compare le circuit et la classe de la session qui s'achève à ceux qu'il avait écrits. Si vous avez changé l'un ou l'autre dans les menus du jeu après la préparation, c'est une autre course, et elle n'est délibérément pas arbitrée — pas de résultat, pas de manche consommée, rien d'inscrit dans votre carrière. Le journal nomme les deux côtés de l'écart quand cela se produit.

Il existe aussi une panne plus rare qui mérite d'être nommée, parce qu'elle a produit le signalement « ça m'arrive de temps en temps » : le jeu redémarre un compteur interne quand il change de session, et le mod se servait de ce compteur pour savoir s'il avait attrapé une image à moitié écrite. Tombez du mauvais côté de ce redémarrage et toutes les lectures étaient refusées, en silence, pour le reste de la course — une course gagnée et rien d'enregistré. C'est corrigé.

**La course d'étalonnage est redemandée sans arrêt.** Sa condition se lève quand la course est arbitrée : tout ce qui précède s'y applique donc. À cela s'ajoute que le leader doit franchir la ligne. [La course de calibration](FR-The-Calibration-Race) donne le détail.

**Le résultat est sorti faux après un retour aux stands.** Rentrer au garage est un abandon : AMS2 vous marque comme abandonnant, le mod enregistre un **DNF**, et vous n'avez aucun point plutôt que la place que vous occupiez. Si vous avez fini plus tôt et voulez que la course soit arbitrée honnêtement, servez-vous du **Simulate to end** du jeu avant de quitter la session — c'est à cela que sert le conseil de chargement *Finished early? Press 'Simulate to end' to settle the race*. Si vous partez alors que la course tourne encore, le mod arbitre à partir de l'image qu'il tenait, et il rafraîchit cette image jusqu'au moment où vous partez : ce qui est écrit est donc le dernier classement qu'il a vu, et non l'instant où vous êtes sorti de la voiture. Une bizarrerie liée est corrigée : à la ligne d'arrivée, AMS2 bascule sa caméra sur une autre voiture, et le résultat pouvait être lu sur celui que la caméra avait attrapé — la position de quelqu'un d'autre, le meilleur tour de quelqu'un d'autre, un DNF qui n'était pas le vôtre. Votre ligne est désormais retrouvée par votre propre nom. [Lire vos résultats](FR-Reading-Your-Results) explique ce que l'arbitrage peut voir et ce qu'il ne peut pas voir.

**Vous gagnez tout sans rouler.** C'est **Race simulation (debug)**, qui fait exactement ce qu'il annonce : *races don't launch in the game; the mod generates the result (mostly podiums, can fail) to test career progression*. Cherchez **Race simulation: ON** sur l'écran **Play** ou la pastille **SIM** ; le même réglage se trouve dans **Settings**. Désactivez-le et la course suivante se lance pour de vrai.

## Des nombres qui se lisent mal

**Le REP du coin supérieur droit n'est pas votre réputation.** Sous votre nom, l'application imprime **REP** suivi d'un nombre à quatre chiffres, et ce nombre est votre **Rating**. L'étiquette est au mauvais endroit. Elle sera corrigée ; d'ici là, lisez ce coin comme votre Rating. Vos points de réputation sont le nombre à deux ou trois chiffres affiché dans **Market** (l'onglet du marché des pilotes), sous **REPUTATION**. La même erreur d'étiquette se retrouve sur chaque offre, où **REPUTATION REQUIRED** est un chiffre sur l'échelle du Rating — comparez-le au coin, pas au panneau **REPUTATION**. [Glossaire](FR-Glossary) met les deux nombres côte à côte.

**P0 et 0 point dans un championnat où vous êtes engagé.** Ce n'est pas une saison effacée. **MY CHAMPIONSHIPS** imprime votre place dans le tableau de la série, et vous n'êtes pas dans ce tableau tant qu'une manche n'a pas été arbitrée : une série que vous avez rejointe sans encore y courir se lit donc comme un zéro. Elle se remplit à votre première manche arbitrée ; si vous en avez couru une et que cela reste à zéro, c'est que cette manche n'a pas été arbitrée, et la section ci-dessus est l'endroit où chercher. Tous les tableaux sont remis à zéro au changement d'année, par construction — le classement final de la saison passée est archivé, pas perdu.

**Des dégâts facturés sur une voiture que vous n'avez jamais courue.** Deux choses différentes produisent cela, et [L'argent](FR-Money) les sépare. La prime d'assurance, **Insurance premium**, à la fin de saison, est facturée pour chaque contrat que vous détenez au passage d'année, y compris un contrat signé pendant la fenêtre de transferts pour une saison qui n'a pas commencé : elle peut donc arriver avant la première manche de ce baquet. Les dégâts d'une tentative que vous avez relancée sont une autre affaire et ne sont plus facturés : la note de réparation est mesurée à partir d'un état de référence pris à chaque ligne de départ, si bien que seule la course qui compte est facturée et qu'un dernier essai propre compte comme propre.

**Toutes les courses sont plus longues que le réservoir.** C'était un vrai défaut : le multiplicateur se mesurait à un étalon fixe au lieu de la course que vous couriez réellement, si bien qu'une course de quatorze tours demandait de quoi en faire vingt et un. Il suit désormais votre seul choix de distance et ne peut jamais demander plus d'un plein.

**La course d'étalonnage a du carburant pour un tour.** Même défaut, même correction. L'étalonnage est une course courte fixe qui tourne toujours sur sa distance entière : rien n'est mis à l'échelle pour elle. Si vous le voyez encore, réglez **Fuel usage** sur **Off** dans **Settings** → **Race setup** → **Auto race multipliers**.

**Les pneus ne s'usent jamais.** Avec **Tyre wear** sur **On**, *full distance stays at x1, shorter ones scale up to x5* : une course de distance complète tourne donc avec une usure authentique et une course courte est relevée pour compenser. Des pneus qui restent verts toute la course veulent dire que le réglage est sur **Off** et que c'est votre propre réglage Automobilista 2 qui s'applique. Dans les deux cas, votre réglage global est remis en place après chaque course. [Météo et format de course](FR-Weather-And-Race-Format) contient la ligne d'aperçu qui vous donne les deux axes avant de lancer.

## La grille en piste

Automobilista 2 rattache chaque pilote IA à une voiture par le nom de la livrée. Si ce nom ne correspond à aucune livrée réellement installée, le jeu jette toute l'inscription de cette voiture et y met un de ses propres pilotes avec des aptitudes par défaut — sans erreur, sans avertissement, et tout ce que vous remarquez, c'est que l'IA se comporte bizarrement et que les noms vous sont inconnus. Le mod compare la grille réelle à ce qu'il a écrit, à chaque course, et écrit la cause et la solution dans le journal d'assistance quand trop peu des voitures qu'il peut juger sont les nôtres. Il reste muet sur une grille courte ou devant un unique figurant générique, deux situations normales.

| Symptôme | Ce que c'est |
|---|---|
| Les noms en course ne sont pas ceux qu'affiche l'application | Le jeu court la grille qu'il a lue à son démarrage. AMS2 ne lit les grilles qu'au lancement. Le bandeau **The grids on track are out of date** propose **Restart AMS2 now** et s'en charge. |
| Tout le plateau est fait des pilotes anonymes du jeu | La grille a été jetée. En général un pack de livrées qui a renommé les peintures que notre grille désigne. Retirez-le ou désactivez-le, ou régénérez les grilles depuis **Settings**, puis relancez le jeu. Le journal liste les pilotes qu'il n'a pas reconnus. |
| Seuls certains circuits le font — Monza, Le Mans, les ovales | Ces circuits font tourner un autre kit aérodynamique et le jeu cherche la grille sous un autre nom de classe. C'est un constat différent du précédent et le journal le dit franchement, car vous envoyer désinstaller des skins qui n'y étaient pour rien était l'ancienne erreur. La grille est écrite pour toutes les variantes que nous connaissons ; s'il en passe une entre les mailles, le journal imprime le nom de classe à signaler. |
| Le même pilote apparaît deux fois, avec un numéro après le nom | Une classe que la carrière ne court jamais n'a pas de plateau de championnat derrière elle : sa grille répète donc une distribution courte sur les livrées et les numérote pour garder des noms uniques. Sur une classe de carrière, chaque personne apparaît une fois, et le classement compte un pilote une fois par manche, sur son meilleur résultat, quel que soit le nombre de fois où la grille le liste. |
| Un rival affiche un identifiant plutôt qu'un nom — un préfixe court et un long nombre | Un pilote inventé par le monde à un changement de saison dont le nom n'a pas pu se construire : il apparaît donc à partir de votre deuxième saison. À signaler, avec la saison et la série. |

[Rivaux et grilles](FR-Rivals-And-Grids) explique d'où vient chaque plateau et pourquoi la taille de grille est figée.

## Des boutons qui ne font rien

**Le bouton d'acceptation d'une offre.** La signature passe par une série de vérifications, et un refus est nommé à l'écran : **You already have a contract with this series for that season**, **Your exclusive contract blocks signing for that season**, **You can't cover this seat's buy-in**, **You need this championship's superlicense first**, **The signing window is closed**, **This offer is no longer available**, **The deal fell through — refresh the market and try again**, **Could not complete the action — refresh and try again**. Les deux derniers sont ceux qui n'ont pas de cause unique nommée : revenez à **Market** et rouvrez l'offre. Voir [Les offres](FR-Offers) et [L'écran **Market**](FR-Market).

**Résilier un contrat parmi plusieurs.** Il n'y a pas de bouton unique qui les termine tous, c'est volontaire. Chaque fiche de contrat porte son propre **Terminate contract**, dans **Paddock** (l'onglet des baquets et de ceux qui les occupent) → **MY CONTRACTS**. Si l'onglet entier a disparu, l'en-tête affiche **DECISION WEEK** et il revient à la fin de cette semaine-là. Voir [Contrats](FR-Contracts).

**Des manches du calendrier qui refusent le clic.** Quatorze championnats — la Formule 1, le WEC, l'IMSA GTP, l'Indycar et les plateaux GT et prototypes d'usine — sont des grilles fermées dans lesquelles on n'entre pas de soi-même, et le calendrier les peignait autrefois comme disponibles avant de refuser en silence. Ils affichent désormais **By invitation**, avec la voie d'accès : *Closed grid — teams hire from the Market. Sign a contract to race here.* Les manches de souvenirs d'époque de ces mêmes classes étaient prises dans ce filet par erreur et sont de nouveau ouvertes, parce que le ticket d'entrée d'un souvenir est la voiture, pas un contrat. Une manche peut aussi porter **Requires superlicense**, **Requires DLC** ou **One race per day**.

**Des événements spéciaux inaccessibles.** Une carte d'événement n'est cliquable que tant qu'il est en cours, jouable et son contenu installé. Les cartes à venir et terminées ne sont volontairement pas cliquables et la pastille dessus dit laquelle des deux. **NEEDS {product}** ou **MISSING CONTENT** veut dire que l'événement tourne sur un circuit ou une classe que vous ne possédez pas, et une fois que vous les possédez, l'événement s'ouvre tout seul. Un événement réservé aux soutiens est cliquable et vous emmène sur Patreon. Un événement qui ne peut pas être construit vous donne **Couldn't set this event up**. Voir [Les événements spéciaux](FR-Special-Events).

**Le bouton Open event d'un courrier d'invitation qui ne faisait rien.** C'était bien réel. Le bouton cherchait l'événement dans la liste chargée au démarrage, et cette liste était lue une fois, pendant que la copie fraîche était encore en cours de téléchargement — ratez cette course et le bouton restait mort pour toute la session, sans erreur nulle part. La liste est relue dès que le téléchargement arrive, et un événement toujours introuvable est inscrit dans le journal d'assistance avec ce qui était demandé. Notez aussi qu'un événement fraîchement téléchargé n'apparaît pas dans un AMS2 déjà lancé ; il est là après un redémarrage du jeu.

**Un pack de skins installé qui refuse d'afficher INSTALLED.** La pastille ne parle pas du fichier que vous avez déposé, elle parle des peintures présentes dans votre jeu : elle compte combien des livrées du pack elle retrouve réellement. Relancez AMS2 d'abord, car le jeu ne lit les livrées qu'au démarrage, et ni la pastille ni le véritable aperçu n'apparaissent avant. Si cela refuse encore, c'est que les peintures de votre jeu ne portent pas les noms livrés par ce pack, ou qu'un second pack pour la même voiture a été installé après lui — avec deux packs pour une voiture, seul celui qui correspond au plus grand nombre de peintures obtient la pastille. Avoir 7-Zip installé ne concerne que le déballage de l'archive, et le cas du 7-Zip manquant le dit franchement : **Unpacking the file needs 7-Zip, and it was not found on this PC. Install it and drop the pack again.** Voir [**Skins**](FR-Skins).

## Des noms et des étiquettes qui semblent faux

**Un courrier avec un nom de circuit interne.** Les courriers d'après-course, **Times** (l'onglet des temps) et le journal de course collaient autrefois le lieu et la variante l'un à l'autre — « Silverstone Silverstone_Intl_2019 ». Ils se rejoignent correctement désormais, et vous obtenez le nom lisible. Les entrées déjà écrites dans une ancienne carrière gardent l'ancien texte.

**Une classe classée dans la mauvaise discipline.** La discipline est ce qui regroupe les séries en familles et les colore dans **Race** (l'onglet des courses) et **Tree** (l'onglet de l'arbre des catégories). Elle est déduite de la série là où cela fonctionne et déclarée explicitement là où la déduction était fausse, et un lot de séries qui retombaient par défaut sur les monoplaces — coupes de tourisme, échelons d'entrée, monotypes GT, prototypes — sont nommées explicitement maintenant. Le kartcross relève du rallycross, les Caterham de l'échelle d'entrée, et les deux correspondent partout. Si l'une atterrit encore dans la mauvaise famille, signalez le nom de la série. Voir [Séries et époques](FR-Series-And-Eras).

**Des souvenirs qui vous donnaient plusieurs pères.** Corrigé. **Memories** (l'onglet des souvenirs) déduit la place de chaque époque dans votre arbre généalogique à partir de l'année de naissance de votre fiche de pilote, et deux époques tombées dans la même génération étaient toutes deux appelées votre père. Seule la décennie la plus récente d'une génération est désormais la ligne directe — père, grand-père, arrière-grand-père — et le reste de cette génération devient vos oncles et grands-oncles, si bien que l'arbre se lit comme une famille. Une autre année de naissance sur votre fiche déplace tout l'arbre, et c'est voulu, pas un défaut. Voir [**Memories**](FR-Memories).

## Volants, manettes et entrées

**Votre volant ne marche plus dans le jeu.** Commencez ici, car c'est presque toujours la même chose. Le mod entre dans Automobilista 2 par un fichier que l'application pose à côté de l'exécutable du jeu avant le lancement, et ce fichier est `dinput8.dll` — la bibliothèque Windows même dont le jeu se sert pour lire volants et pédales. Le nôtre repasse chaque appel directement à la copie de Windows, les entrées passent donc intactes ; mais une copie périmée ou endommagée de ce fichier, c'est un volant devenu muet.

Trois faits rendent la solution évidente :

- L'application retire ce fichier quand vous la fermez, Alt+F4 compris, et nettoie un reste à son démarrage suivant si elle a été tuée plutôt que fermée. Windows ne supprime pas un fichier que le jeu tient ouvert : si AMS2 tourne encore, l'application attend qu'il se termine ; si le jeu survit à cette attente, c'est le démarrage suivant de l'application qui s'en charge.
- Appuyer sur **Play** écrit une copie fraîche à chaque fois. Une mise à jour d'AMS2 qui le supprime ne met rien en péril — le **Play** suivant le remet.
- Lancer AMS2 directement depuis Steam, application fermée et ce fichier absent, vous donne votre jeu ordinaire, sans mod. C'est le test qui dit si le mod est impliqué ou non.

Donc : fermez AMS2, puis ouvrez et fermez l'application une fois, puis démarrez AMS2 depuis Steam et vérifiez le volant. Si cela marche, relancez par **Play**. Si le fichier est toujours dans le dossier du jeu avec l'application fermée, supprimez-le à la main. Et si vous aviez déjà votre propre `dinput8.dll` venant d'un autre mod, le nôtre ne l'écrase jamais : le vôtre est mis de côté sous le même nom suivi de `.ztobak` et remis en place quand le nôtre repart — mais tant que le nôtre est là, c'est cet autre mod qui ne se charge pas. [Mise à jour et désinstallation](FR-Updating-And-Uninstalling) énumère tout ce que le mod écrit dans votre dossier de jeu et qui reprend chaque chose.

**Votre volant n'est pas listé dans l'application.** C'est tout autre chose, et ce n'est pas un défaut. **Settings** → **Controller / wheel** montre ce que l'application peut voir, et un appareil se lit comme absent tant que vous n'y avez pas touché : *No device detected yet. Press a button on your controller or wheel with this window in front: the browser does not reveal a device until you do.* Appuyez sur quelque chose avec l'application au premier plan et il apparaît, avec le bouton ou l'axe que vous pressez affiché en direct sous la forme **Button** ou **Axis** suivi d'un numéro. Les affectations sont gardées par appareil : une installation avec un volant, une manette et un boîtier de boutons en tient donc trois séparées, et **Reset to defaults** ne défait que celle que vous regardez. La croix directionnelle d'un volant arrive sous forme d'axe et est acceptée comme telle. Voir [Naviguer sans souris](FR-Navigating-Without-A-Mouse).

**Une dernière règle d'entrée, pour la préparation elle-même.** Tant que **Setting up your race…** est à l'écran, le jeu ne peut pas distinguer vos clics de ceux du mod, et un coup de volant atterrit dans le même menu. C'est ce que demande **Don't touch the mouse, keyboard or wheel until you see ALL SET on screen.**

## Si quelque chose cloche

- **« Ça dit AMS2 didn't start in time, alors que j'avais coupé l'antivirus et tout »** — l'antivirus produit le panneau **AMS2 bridge could not start**, jamais un délai dépassé. Un délai dépassé, c'est Steam qui traîne, un sélecteur de lancement qui attend une réponse, ou un lancement annulé. Laissez l'application ouverte ; elle se raccroche d'elle-même quand le jeu finit par répondre.
- **« Ça reste sur Connecting… indéfiniment »** — vérifiez qu'AMS2 est bien sur son propre menu principal et pas derrière le sélecteur de lancement de Steam, et qu'une seule copie du jeu est ouverte. Deux copies, et aucune des deux ne se raccroche.
- **« Mon antivirus dit que c'est un virus. Est-ce sans risque, et qu'est-ce que j'exclus ? »** — comparez d'abord le SHA-256 de l'installateur à la liste de la version, puis signalez la détection à votre éditeur. Si vous voulez tout de même une exception, ce sont trois dossiers : le dossier d'installation, `%LOCALAPPDATA%\ZeroToApex`, et votre dossier Automobilista 2.
- **« Le jeu a gelé plusieurs minutes sur le menu principal quand j'ai appuyé sur Race »** — c'est la fouille mémoire derrière **Setting up your race…**. Elle a disparu. Sur une version plus ancienne, activez **Low RAM (experimental)** et relancez.
- **« Je suis coincé sur l'écran d'avertissement »** — cet avis ne bloque jamais : il décompte et lance la course lui-même, et **Continue** le saute. Ce qui est bloqué, c'est le lancement derrière. Vérifiez qu'AMS2 tourne et lisez le journal d'assistance.
- **« La pastille dit CHECK THE SETUP »** — lisez la deuxième ligne, qui nomme les groupes qui ne sont pas passés. Un préréglage resté actif dans le jeu, un changement manuel fait dans ses menus, ou une fenêtre de bureau cachée en VR sont les trois raisons habituelles.
- **« Il n'y avait ni voile ni pastille du tout »** — quelque chose enveloppe le moteur de rendu du jeu. Le journal d'assistance le nomme, et pour Smooth Motion de NVIDIA il nomme aussi le réglage.
- **« J'ai gagné et rien n'a été enregistré »** — Shared Memory. La pastille avant le départ aurait affiché **SHARED MEMORY OFF**. Réglez-le dans AMS2 et relancez le jeu.
- **« L'application attend encore alors que j'ai fini il y a longtemps »** — franchir la ligne n'est pas quitter la session. Sortez vers le menu principal d'AMS2 et l'application passe devant avec votre résultat.
- **« Je suis rentré aux stands et ça a écrit un DNF »** — rentrer au garage est un abandon. Servez-vous plutôt de **Simulate to end** quand vous voulez finir plus tôt.
- **« Mon championnat affiche P0 »** — vous n'avez pas encore de manche arbitrée dans cette série. Ce n'est pas une saison perdue.
- **« REP dans le coin fait quatre chiffres et ma réputation non »** — ce coin est votre Rating. L'étiquette est fausse et sera corrigée.
- **« Je n'arrête pas de gagner sans rouler »** — **Race simulation (debug)** est activé. Désactivez-le sur l'écran **Play** ou dans **Settings**.
- **« L'IA se comporte bizarrement et je ne reconnais pas les noms »** — relancez d'abord AMS2 depuis l'application, puisque les grilles ne sont lues qu'au lancement. Si cela persiste, la grille a été jetée et le journal d'assistance en nomme la raison.
- **« Une manche de championnat refuse de s'ouvrir »** — cherchez **By invitation**, **Requires superlicense**, **Requires DLC** ou **One race per day** dessus.
- **« L'application se ferme toute seule sans erreur »** — lancez la version actuelle une fois, laissez-la se fermer, et envoyez `app_panic.log` du dossier des journaux avec votre signalement.
- **« Mon volant est mort dans le jeu après une mise à jour »** — fermez AMS2, ouvrez et fermez l'application une fois pour qu'elle retire le fichier qu'elle pose dans le dossier du jeu, puis essayez le jeu directement depuis Steam.
- **« Mon volant n'est pas listé dans Settings »** — appuyez sur un de ses boutons avec la fenêtre de l'application devant. Rien n'apparaît avant.
- **« Je veux courir en ligne juste après »** — fermez l'application et relancez le jeu d'abord. Les conseils de chargement disent la même chose.

## Voir aussi

- [Signaler un bug](FR-Reporting-A-Bug)
- [Se raccrocher à AMS2](FR-Linking-With-AMS2)
- [Configuration requise et compatibilité](FR-Requirements-And-Compatibility)
- [Réglages AMS2 obligatoires](FR-Required-AMS2-Settings)
- [Installation](FR-Installing)
- [Mise à jour et désinstallation](FR-Updating-And-Uninstalling)
- [Lire vos résultats](FR-Reading-Your-Results)
- [Rivaux et grilles](FR-Rivals-And-Grids)
- [Météo et format de course](FR-Weather-And-Race-Format)
- [La course de calibration](FR-The-Calibration-Race)
- [L'argent](FR-Money)
- [Les événements spéciaux](FR-Special-Events)
- [**Skins**](FR-Skins)
- [**Memories**](FR-Memories)
- [Naviguer sans souris](FR-Navigating-Without-A-Mouse)
- [Dépannage de la VR](FR-VR-Troubleshooting)
- [Limites connues](FR-Known-Limitations)
- [Glossaire](FR-Glossary)

---

[English](Troubleshooting) · [Español](ES-Troubleshooting) · [Português](PT-Troubleshooting) · [Italiano](IT-Troubleshooting) · [Deutsch](DE-Troubleshooting) · **Français** · [Русский](RU-Troubleshooting) · [한국어](KO-Troubleshooting)

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
