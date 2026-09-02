# Questions fréquentes

Des réponses courtes aux questions les plus posées, chacune renvoyant à la page qui traite le sujet en entier.

## Le REP du coin est votre Rating

Sous votre nom, dans le coin supérieur droit de chaque écran, l'application imprime **REP** et un nombre à quatre chiffres. Ce nombre est votre Rating : votre niveau sportif, celui auquel une équipe vous mesure. Ce ne sont pas vos points de réputation. L'étiquette est au mauvais endroit. Elle sera corrigée, et d'ici là vous devez lire ce coin comme votre Rating.

Vos points de réputation sont un autre nombre. Ils partent de 0, restent à deux ou trois chiffres pendant longtemps, et vivent dans **Paddock** (l'onglet des baquets et de ceux qui les occupent) → **OPPORTUNITIES**, sous le titre **REPUTATION**. Après une course, **Results** vous met les deux sous les yeux en même temps, sous forme d'une carte **ELO** et d'une carte **REP**, chacune avec son avant, son après et sa variation. Ce duo est la preuve la plus rapide qu'il s'agit de deux choses distinctes.

Savoir lequel est lequel décide de la façon dont vous lisez une exigence. Une offre qui affiche **REPUTATION REQUIRED** avec un nombre à quatre chiffres demande du Rating : comparez-le au coin. Un baquet verrouillé par **Requires Title reputation (REP 400)** demande des points de réputation : comparez-les au panneau **REPUTATION**. Une offre qui en veut 1400 alors que le panneau dit que vous en avez 85 n'est pas cassée — ce sont deux échelles différentes.

Aucun de ces deux nombres n'ouvre de catégories. C'est votre niveau de carrière qui le fait, et l'**XP** est la seule chose qui le fasse monter. [Glossaire](FR-Glossary) sépare les quatre notions et dit ce qui fait bouger chacune.

## Avant d'installer

Il vous faut Windows 10 ou 11 en 64 bits, et Automobilista 2 acheté sur Steam et lancé au moins une fois pour que le jeu ait écrit son dossier utilisateur. Linux, Proton et le Steam Deck ne sont pas pris en charge et ne sont pas testés. [Configuration requise et compatibilité](FR-Requirements-And-Compatibility) explique pourquoi cette réponse est plus ferme qu'un simple « c'est une application Windows ».

Vous n'avez pas besoin de tous les DLC. Dans **Tree** (l'onglet de l'arbre des catégories), 27 des 102 fiches portent l'étiquette violette **DLC** et les 75 autres catégories tournent sur du contenu que le jeu vous a déjà donné. Un circuit manquant n'annule pas une manche, il la déplace, et la fiche dans **Race** (l'onglet des courses) le dit avec **⇄ swapped** ; une catégorie sans aucune voiture utilisable se verrouille à la place, avec **Requires DLC** et le nom du pack. [Les DLC et le contenu manquant](FR-DLC-And-Missing-Content)

Le triple écran est pris en charge. Ce qui bloque une configuration à trois écrans, c'est presque toujours le mode d'affichage derrière, car ces installations sont en général laissées en plein écran et l'étape **Display requirement** de l'assistant de premier démarrage ne passe au vert que si elle lit une fenêtre sans bordure. **Fix it for me** règle cela le jeu fermé.

Les antivirus réagissent parfois à l'application, parce que vous offrir un mode carrière suppose d'attacher une couche au jeu pendant qu'il tourne. Le téléchargement est signé et chaque version publie une liste d'empreintes SHA-256 : vous pouvez donc vérifier le fichier que vous avez avant de l'exécuter. Si vous décidez de faire une exception, deux dossiers couvrent tout ce qui appartient à l'application : celui où vous avez installé, et `%LOCALAPPDATA%\ZeroToApex`. [Installation](FR-Installing) donne l'ordre complet à suivre, quarantaine d'abord. L'antivirus a son propre écran, **AMS2 bridge could not start**, il n'est donc jamais la cause d'un délai de lancement dépassé.

Tout ce que fait la carrière est en solo. Votre course est écrite dans le **Custom Race** d'Automobilista 2 et le résultat en est relu : rien de tout cela ne touche aux salons en ligne, et il n'y a ni coopératif ni carrière partagée au programme. [Limites connues](FR-Known-Limitations)

## C'est à l'application de lancer le jeu

Appuyez sur **Play**. L'application pose son fichier de liaison dans votre dossier Automobilista 2, démarre le jeu via Steam, et reste en conversation avec lui. Lancer AMS2 vous-même, depuis Steam ou depuis un raccourci, vous donne un AMS2 ordinaire, sans mod : Windows ne lit ce fichier qu'au démarrage du jeu, et un jeu déjà lancé ne peut donc pas être rejoint après coup. Aucun réglage n'y change rien, et le bouton propose **Restart AMS2** à la place. [Se raccrocher à AMS2](FR-Linking-With-AMS2)

Deux réglages du jeu doivent être bons. **Shared Memory** doit être sur **Project CARS 2** dans les options système du jeu, avec un redémarrage ensuite — sans cela, le mod ne voit jamais votre course commencer ni se terminer, et rien n'est arbitré. Et AMS2 doit tourner en fenêtre sans bordure, parce que l'application recouvre la fenêtre du jeu pendant que vous gérez votre carrière et rend l'écran quand vous roulez. L'assistant de premier démarrage vérifie les deux. [Réglages AMS2 obligatoires](FR-Required-AMS2-Settings)

**AMS2 didn't start in time.** ne met pas fin à la tentative. L'application attend environ deux minutes, et les causes habituelles sont du côté de Steam : une mise à jour, une compilation de shaders après un correctif du jeu, un disque froid, ou le sélecteur de lancement de Steam resté ouvert en attente d'une réponse que personne ne lui a donnée. Laissez l'application ouverte — elle se raccroche d'elle-même quand le jeu finit par répondre.

**Connecting…** pendant un moment ne veut rien dire en soi, car AMS2 met bien plus que quelques secondes à atteindre son propre menu principal, et plus longtemps encore en VR. Ne le prenez pour un vrai problème qu'une fois le jeu resté un moment sur son menu principal. La seule cause à connaître est qu'une seule copie du jeu peut tenir le lien : avec deux AMS2 ouverts, aucun des deux ne se connecte. [Dépannage](FR-Troubleshooting)

## Préparer la course

Pendant que le mod écrit votre course, ne touchez ni à la souris, ni au clavier, ni au volant, jusqu'à ce que le voile se lève. Un seul de vos clics atterrit dans le même menu et défait tout. Puis lisez la pastille au lieu de la survoler du regard.

| Pastille | Que faire |
|---|---|
| **ALL SET** | Démarrez. Plusieurs valeurs n'apparaissent sur l'écran Custom Race qu'une fois la course chargée : ne « corrigez » donc rien. |
| **CHECK THE SETUP** | Une partie n'est pas passée, et la ligne en dessous nomme les groupes. **CAR** ou **TRACK** là-dedans signifie que la course n'est pas celle qu'annonce votre calendrier. Ressortez et relancez. |
| **SHARED MEMORY OFF** | Cette course ne sera pas arbitrée du tout. Corrigez le réglage dans AMS2 et relancez le jeu avant de rouler. |

Trois choses font qu'une préparation n'aboutit qu'à moitié : un préréglage resté actif dans le jeu, qui filtre la liste des circuits et écrit ses propres règles dans le même écran que celui où le mod écrit ; une voiture ou un circuit que vous avez changé à la main dans les menus du jeu entre deux lancements ; et, en VR, une fenêtre de bureau réduite ou cachée pendant que le mod la pilote. Sur un week-end multiclasse, un **RIVALS** qui se relit différemment est normal — le jeu reprend la main sur la répartition des voitures entre les classes.

Le nombre qui décide du temps que vous allez passer en piste est le gros chiffre sous **RACE LENGTH**, pas l'en-tête de la manche : une manche de six heures à 25 %, cela fait encore une heure et demie. Raccourcir une course du calendrier ne vous coûte rien, car la dotation est celle de la manche quelle que soit la distance parcourue. Les événements spéciaux font exception et le disent sous les boutons. Si le sélecteur est grisé, cherchez la pastille dorée de verrouillage dans l'en-tête : **ASSESSMENT: ALL FIXED**, **TRYOUT: TEAM CAR** et un remplacement accepté figent la longueur, tandis que **SET BY CONTRACT** et **CHAMPIONSHIP LIVERY** ne la figent pas. [Météo et format de course](FR-Weather-And-Race-Format) · [L'écran de préparation de course](FR-Pre-Race)

## Des résultats qui n'arrivent pas, et des résultats qui se lisent mal

Franchir la ligne et quitter la course sont deux étapes différentes, et l'application attend la seconde. Lisez le titre de l'écran d'attente : **Race launched** veut dire que la course n'est pas encore arbitrée, **Race scored** veut dire que votre résultat existe et qu'il attend que vous quittiez la session pour revenir au menu principal du jeu.

Une course qui n'a pas compté du tout, c'est presque toujours **Shared Memory**. Avant le départ, la pastille dans le jeu aurait affiché **SHARED MEMORY OFF**. L'autre cause, c'est une course qui n'est pas celle que l'application avait préparée : changez le circuit ou la classe dans les menus du jeu après que le mod a écrit votre course et le résultat est jeté. Cela vaut aussi pour la course d'étalonnage, ce qui explique qu'elle puisse être redemandée après que vous l'avez courue.

Rentrer au garage est un abandon : vous obtenez donc **DNF** plutôt que la place que vous occupiez. Si vous avez fini plus tôt, servez-vous du **Simulate to end** du jeu avant de quitter la session. Les pénalités ne sont pas lues du tout : le mod surveille les contacts, les tours invalidés, les drapeaux noirs et les dégâts, une pénalité pour excès de vitesse dans la voie des stands ne vous atteint donc que par la position à laquelle vous terminez, et une pénalité en temps ajoutée par le jeu après le drapeau arrive trop tard pour être vue. [Lire vos résultats](FR-Reading-Your-Results) · [Limites connues](FR-Known-Limitations)

**P0** et zéro point dans un championnat que vous avez rejoint n'est pas une saison effacée. **MY CHAMPIONSHIPS** imprime votre place dans le tableau de la série, et vous n'êtes pas dans ce tableau tant qu'une manche n'a pas été arbitrée. Dans **Times** (l'onglet des temps), un tiret dans **GAP** veut dire « pas d'écart fiable ici » et jamais « doublé », et le journal garde vos 80 dernières courses. [Championships](FR-Championships) · [Temps de course](FR-Times)

## L'argent

Vous démarrez avec 20 000 crédits. Être à sec ne met pas fin à une carrière : le solde ne peut pas passer sous zéro, le bouton de lancement devient **Need · Cr N** et ne fait tout simplement rien, et la prime d'assurance de saison est sautée plutôt que prélevée, puis prise plus tard quand vous pouvez la couvrir.

Vous ne pouvez pas vendre une voiture. **Garage** (l'onglet du garage) marque tout ce que vous possédez **◆ Collectible** et il n'y a nulle part d'action de vente. Les cartes de sponsor sont la seule chose que vous puissiez reconvertir en crédits, à 40 % de ce que vous y avez mis — et en offrir une à une équipe pendant une négociation la détruit pour rien : vendez plutôt que d'offrir si ce qu'il vous faut, c'est de l'argent.

La boutique de sponsors n'est pas un onglet. C'est une étape après **Results**, et elle ne s'ouvre que si vous finissez dans les trois premiers de votre classe. Celle que vous avez laissée passer vous attend : **Sponsors** (l'onglet des sponsors) porte **Shop pending from your last race — Open** jusqu'à ce que vous vous en serviez. [La boutique de sponsors](FR-Card-Shop) · [Les cartes de sponsors](FR-Sponsor-Cards)

Deux factures sont souvent confondues. La franchise, **Deductible**, dans **Results**, est votre part sur les réparations du week-end, et elle croît avec la violence des chocs encaissés. La prime d'assurance, **Insurance premium**, à la fin de saison, est la facture annuelle, prélevée une fois pour chaque contrat que vous détenez au passage d'année — y compris un baquet signé pendant la fenêtre de transferts qui n'a pas encore couru une manche, ce qui explique que des dégâts puissent sembler facturés sur une voiture que vous n'avez jamais pilotée.

Une série qui semble ne rien payer a en général un problème de voiture plutôt que de dotation. Les catégories d'époque et les prototypes de pointe tournent sur des dotations maigres, et c'est voulu : y louer une voiture peut coûter plus que ce que rapporte la victoire, et la même série redevient rentable dans une voiture qui vous appartient. Le même calcul vaut avant un événement spécial, où la dotation diminue proportionnellement à la longueur de course choisie alors que la location, elle, ne diminue pas. [L'argent](FR-Money) · [Les événements spéciaux](FR-Special-Events)

## Contrats, offres et calendrier

Il n'y a pas d'onglet Market. Les offres sont dans **Paddock** → **OPPORTUNITIES**, et tous les boutons « allez voir les offres » de l'application y mènent.

Deux boutons disent apply et font le contraire l'un de l'autre. **Apply** sur un baquet dans **THE PADDOCK** vous inscrit dans la course à ce baquet : cela ne coûte rien, ne signe rien, et se tranche en décembre, ce qui explique que vous puissiez postuler à un baquet dont vous ne remplissez pas l'exigence. **APPLY** à l'intérieur d'une offre signe le contrat sur-le-champ, et c'est le même bouton qui affiche **ACCEPT CONTRACT** quand c'est l'équipe qui est venue vous chercher. Un refus est toujours nommé à l'écran — **The signing window is closed**, **You can't cover this seat's buy-in**, **You need this championship's superlicense first** et les autres. [Les offres](FR-Offers) · [Négocier](FR-Negotiating)

Les équipes ne signent qu'entre le 1er septembre et la semaine de décision du 15 décembre, et dans cette fenêtre elles recrutent pour la saison suivante. Signez en octobre et vous finissez l'année en cours dans le baquet que vous occupez déjà. Votre première année de carrière fait exception : elle démarre en présaison avec la fenêtre déjà ouverte, et sa semaine de décision tombe le 15 février. Hors de la fenêtre, **OPPORTUNITIES** est vide par construction et le dit.

L'horloge n'avance que si vous la faites avancer, et elle ne revient jamais en arrière. Courir une manche déplace la date jusqu'à cette manche ; tout le reste passe par un saut qui nomme ce que vous allez manquer avant de bouger quoi que ce soit. Une manche manquée à laquelle vous étiez inscrit est un DNF au classement, et sous contrat elle coûte du Rating et vous est comptée à la fin de l'année.

Résilier un contrat met fin à l'accord, pas à l'inscription. Ces manches restent à votre calendrier jusqu'au changement d'année, et les sauter écrit toujours un DNF. Chaque contrat a son propre bouton **Terminate contract** dans **MY CONTRACTS** ; il n'y a pas de bouton unique qui les termine tous. Deux manches le même jour sur des circuits différents se télescopent, et l'une des deux devient un DNF quelle que soit celle que vous courez — la boîte de dialogue **Schedule conflict** le dit avant que vous ne lanciez. Sous tout contrat signé, la voiture et la livrée appartiennent à l'équipe, marquées **SET BY CONTRACT** sur l'écran d'avant-course. [Contrats](FR-Contracts) · [Le marché des pilotes](FR-The-Driver-Market) · [L'horloge et le calendrier](FR-The-Clock-And-The-Calendar)

## L'IA, et le plateau autour de vous

**Career pace**, le choix Easy / Normal / Hard que vous faites à la création de la carrière, met à l'échelle l'argent, le **REP** et l'**XP** que vous gagnez, d'un quart dans un sens ou dans l'autre. Il ne touche pas à l'IA. Il est fixé pour la vie de cette carrière, et **Settings** l'affiche en lecture seule.

Le niveau d'IA est un bloc à part dans **Settings**, sur l'échelle 70 à 120 propre à AMS2. **Medium** ne descend jamais sous 80 parce que 80 est le bas de sa plage ; **Easy** est le préréglage qui tourne en dessous, et **Adaptive** comme **Fixed** descendent jusqu'à 70. Sur un préréglage, le nombre vient du niveau de la série où vous entrez : une série de bas niveau reste donc douce quelle que soit la hauteur de la plage — **Fixed** est le mode qui applique exactement le nombre que vous tapez, partout. Rien dans le changement d'année ne relève tout cela.

Sur **Adaptive**, le grand nombre de la fiche est votre niveau — la moyenne de vos catégories plus votre **Manual trim** — tandis qu'une course tourne au nombre propre à cette catégorie, ce qui explique que l'application et le jeu puissent diverger. Survolez le nombre et lisez **BY CATEGORY**.

L'agressivité sur **Low** ne désarme pas le plateau. Elle abaisse la vigueur avec laquelle tout le monde attaque et défend ; le rival écrit comme agressif reste la voiture la plus agressive en piste, et au-dessus de **Medium**, le jeu aplatit tous les pilotes sur la même valeur. Une course ignore le réglage entièrement : un **Superlicense Test** (le test de superlicence) tourne toujours au maximum. [Difficulté et IA adaptative](FR-Difficulty-And-Adaptive-AI)

Les pilotes en piste sont ceux que le jeu a lus à son démarrage. Quand une signature ou une retraite les rend périmés, l'application le dit avec **The grids on track are out of date** et un bouton **Restart AMS2 now**. Si vous ne reconnaissez aucun nom, c'est que la grille a été jetée plutôt que laissée périmée, et un pack de livrées qui a renommé les peintures que la grille désigne en est la raison habituelle. Vos propres fichiers d'IA personnalisée ne sont jamais détruits : la première fois que le mod touche à une classe, il met votre fichier de côté et le conserve, et **Restore originals** vous les rend tous. Cette restauration tient jusqu'au lancement suivant, car **Play** réécrit les grilles. [Rivaux et grilles](FR-Rivals-And-Grids)

## Contenu, skins et événements

Une voiture qui disparaît du **Garage** la première fois que vous vous raccrochez n'a pas été supprimée. Tant qu'AMS2 n'a pas tourné une fois aux côtés de l'application, rien n'est filtré ; la première lecture de votre installation retire ce que vous ne pouvez pas utiliser. **Settings** → **Content & DLC** → **Manage** nomme le pack et laquelle des trois raisons s'applique — **Not detected**, **Not in your Steam account**, ou une ligne que vous avez vous-même mise sur **Off**. [**Garage**](FR-Garage) · [Les DLC et le contenu manquant](FR-DLC-And-Missing-Content)

Un pack de skins qui refuse d'afficher **INSTALLED** est jugé sur les peintures qu'il retrouve dans votre jeu, pas sur le fichier que vous avez déposé. Relancez AMS2 d'abord, car le jeu ne lit les livrées qu'au démarrage. Avoir 7-Zip installé ne compte que pour le déballage de l'archive, et l'application le dit franchement quand il manque. [**Skins**](FR-Skins) · [Les livrées et les packs de skins](FR-Skins-And-Liveries)

Les événements spéciaux tournent à l'horloge du monde réel, pas à votre date de carrière : avancer l'horloge n'en ouvre ni n'en ferme aucun. Seule une carte **LIVE** est cliquable ; **NEEDS {PRODUCT}** veut dire que l'événement tourne sur du contenu que vous ne possédez pas et il s'ouvre tout seul dès que vous le possédez ; un voile hachuré **SUPPORTER CONTENT** vous envoie sur Patreon au lieu de vous mettre en course. Les crédits sont la seule récompense annoncée à l'avance — la dotation en **REP** apparaît sur **Results**, et l'**XP** est faible exprès, car un événement est arbitré comme une course d'entrée de gamme. [Les événements spéciaux](FR-Special-Events)

## Dans le casque

Deux réglages sont souvent confondus. **Game launch mode** est celui qui démarre le jeu en VR — **Flat** ou **VR**, avec le choix du runtime à côté : **SteamVR**, **Oculus VR** ou **Choose in Steam**. **VR overlay panel** est autre chose : le panneau flottant qui montre l'application à l'intérieur du casque. Désactiver le panneau ne vous empêche pas de jouer en VR, et l'activer n'est pas ce qui fait fonctionner la VR.

Le panneau démarre quand vous appuyez sur **Play**, pas quand vous ouvrez l'application : l'ordre qui fonctionne est donc d'appuyer sur **Play**, puis de mettre le casque pendant que le jeu charge. Il se déploie dans les menus et se rétracte quand vous roulez, et rien ne le fait revenir tant que vous êtes en piste. **Choose in Steam** est la voie dont a besoin la compensation pour cockpit dynamique, et elle n'arme rien dans le casque, parce que l'application ne peut pas savoir quelle option vous avez cliquée dans le sélecteur de Steam. [Jouer en VR](FR-Playing-In-VR) · [Naviguer sans souris](FR-Navigating-Without-A-Mouse) · [Dépannage de la VR](FR-VR-Troubleshooting)

## Votre sauvegarde, les mises à jour et l'aide

Votre carrière vit dans `%LOCALAPPDATA%\ZeroToApex`, pas dans votre sauvegarde AMS2, et les mises à jour n'y touchent jamais. Vous pouvez tenir trois carrières à la fois, une par emplacement, chacune avec son argent, ses contrats et sa difficulté par catégorie. Sauvegardez-en une en fermant le jeu et en copiant son dossier hors du dossier des sauvegardes. [Où vit votre sauvegarde](FR-Where-Your-Save-Lives)

L'application vérifie s'il existe une nouvelle version à chaque ouverture. **Later** masque ce panneau jusqu'à la prochaine ouverture de l'application plutôt que de refuser définitivement, et **Install now** télécharge, installe et redémarre l'application pour vous. Relancez AMS2 ensuite également, pour que le jeu relise les grilles. [Versions et mises à jour](FR-Versions-And-Updates)

La désinstallation laisse vos carrières tranquilles, sauf si vous cochez **Delete the application data** sur la page de confirmation du désinstalleur. Elle remet vos fichiers d'IA d'origine en place et retire le fichier par lequel elle se charge ; ce à quoi elle ne touche délibérément pas, c'est le dossier de livrées du jeu, parce que ces peintures sont du contenu de jeu et que les packs d'autres personnes y vivent aussi. [Mise à jour et désinstallation](FR-Updating-And-Uninstalling)

L'application est en anglais et en espagnol, avec le bouton **EN**/**ES** de la barre du haut pour passer de l'un à l'autre. [Aider dans votre langue](FR-Helping-With-Your-Language) traite de l'ajout d'une autre langue.

Quand vous signalez quelque chose, les fichiers à joindre sont ceux qui se trouvent derrière **Settings** → **Support** → **View log**, et la version à citer est dans **Settings** → **Updates**, à la ligne **Current version:**. Chaque tentative de lancement, chaque mouvement d'argent, chaque changement de difficulté et chaque lien perdu sont inscrits dans ce dossier. [Signaler un bug](FR-Reporting-A-Bug)

## Si quelque chose cloche

- **« Je gagne toutes les courses sans rouler et les résultats ont l'air faux »** — **Race simulation (debug)** est activé. Cherchez la pastille ambre **SIM** dans la barre du haut ; le réglage est dans **Settings** → **App preferences**, avec un double sur l'écran **Play**.
- **« Mes onglets ont disparu »** — ils se masquent tant qu'une course est lancée. **Back** vous ramène au **Hub** (l'onglet d'accueil), et ils reviennent une fois le résultat rentré.
- **« Je suis coincé sur l'écran d'avertissement »** — il ne bloque jamais : il décompte et lance la course lui-même, et **Continue** le saute. Ce qui est bloqué se trouve derrière, dans le jeu.
- **« J'ai eu un DNF pour une course à laquelle je n'ai jamais participé »** — vous y étiez inscrit. Un contrat vous inscrit à toute la saison à la signature, et l'inscription survit au contrat.
- **« Deux courses à quelques jours d'écart et l'application parle de télescopage »** — une manche occupe son week-end, pas seulement sa date, et plus la catégorie est grande, plus elle prend de week-end.
- **« J'ai signé deux baquets dans la même fenêtre et ils se télescopent toute l'année »** — la pastille de conflit sur une offre ne compare qu'aux saisons où vous êtes déjà inscrit, et un accord signé dans la fenêtre n'est pas inscrit avant le changement d'année. Lisez plutôt les avertissements dans **Race** et **Championships** (l'onglet des championnats).
- **« Je ne peux plus choisir ma livrée »** — un contrat fixe la voiture et la peinture. L'en-tête d'avant-course affiche **SET BY CONTRACT**.
- **« Le classement me compte deux fois »** — les tableaux sont classés sous le nom que rapporte le jeu, pas sous celui de votre fiche de pilote : un changement de nom les sépare donc jusqu'à ce que le week-end de course suivant les refusionne.
- **« J'ai la superlicence et les manches sont toujours verrouillées »** — ce championnat est aussi une grille fermée. La licence ouvre ses offres ; le baquet, lui, vient toujours d'un contrat. [Superlicences](FR-Superlicenses)
- **« Une manche du calendrier refuse le clic »** — cherchez **By invitation**, **Requires superlicense**, **Requires DLC** ou **One race per day** sur la fiche.
- **« P4 est classé sous P3 »** — c'est normal. Les classes de prototypes se comptent à rebours : P4 est donc celle d'entrée. Lisez le niveau dans la colonne, dans **Tree**.
- **« Toutes les voitures se ressemblent dans l'application »** — les photos de voitures sont construites à partir de votre propre copie du jeu et vous avez sauté cette étape. **Settings** → **Game assets** → **Regenerate**.
- **« Il y a une voiture de sécurité à chaque course »** — **Safety car / Full Course Yellow** est sur **On** par défaut et impose la règle sur tout le calendrier. **Off** la retire.
- **« Mes pneus ne s'usent jamais »** — **Tyre wear** est sur **Off**, c'est donc votre propre réglage Automobilista 2 qui s'applique. Sur **On**, une course de distance complète tourne avec une usure authentique.
- **« Rien n'apparaît dans le jeu : ni voile, ni pastille »** — quelque chose enveloppe le moteur de rendu du jeu, Smooth Motion de NVIDIA étant le cas connu. Le journal d'assistance le nomme.
- **« L'application recouvre la fenêtre de mon jeu »** — c'est le mode gestion, et c'est pour cela qu'AMS2 doit tourner en fenêtre sans bordure. Elle s'efface toute seule au lancement d'une course.
- **« L'application se ferme toute seule sans boîte d'erreur »** — lancez la version actuelle une fois, laissez-la se fermer, et envoyez le journal de panique du dossier des journaux avec votre signalement.

## Voir aussi

- [Glossaire](FR-Glossary)
- [Dépannage](FR-Troubleshooting)
- [Limites connues](FR-Known-Limitations)
- [Votre première course, du début à la fin](FR-Your-First-Race-Start-To-Finish)
- [Réglages AMS2 obligatoires](FR-Required-AMS2-Settings)
- [Se raccrocher à AMS2](FR-Linking-With-AMS2)
- [Lire vos résultats](FR-Reading-Your-Results)
- [L'argent](FR-Money)
- [Contrats](FR-Contracts)
- [Difficulté et IA adaptative](FR-Difficulty-And-Adaptive-AI)
- [Où vit votre sauvegarde](FR-Where-Your-Save-Lives)
- [Signaler un bug](FR-Reporting-A-Bug)

---

[English](FAQ) · [Español](ES-FAQ) · [Português](PT-FAQ) · [Italiano](IT-FAQ) · [Deutsch](DE-FAQ) · **Français** · [Русский](RU-FAQ) · [한국어](KO-FAQ)

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
