# Questions fréquentes

Des réponses courtes aux questions les plus posées, chacune renvoyant à la page qui traite le sujet en entier.

## Rating et REP sont deux nombres

Sous votre nom, dans le coin supérieur droit de chaque écran, l'app affiche **COTE** et un nombre à quatre chiffres. C'est votre niveau sportif, celui auquel une équipe vous mesure.

Vos points de réputation sont un autre nombre. Ils partent de 0, restent longtemps à deux ou trois chiffres, et s'affichent dans **Résultats** sur l'encadré **REP**, à côté de l'encadré **ELO**, chacun avec son avant, son après et sa variation.

Savoir lequel est lequel change la façon de lire une exigence. Une exigence à quatre chiffres demande du Rating. Un volant verrouillé avec **Requires Title reputation (REP 400)** demande des points de réputation.

Aucun des deux nombres n'ouvre de catégories. C'est votre niveau de carrière qui le fait, l'XP le fait monter, et chaque niveau demande aussi une licence de pilote. [Glossaire](FR-Glossary) les distingue et dit ce qui fait bouger chacun.

## Que demande la version 0.8.3 ?

Automobilista 2 **1.7.0** (builds 1.7.0.24 et 1.7.0.25). Sur des builds plus anciens, l'app répond **Version d'AMS2 non prise en charge**. Si vous restez sur la branche `previousbuild` dans Steam, gardez Zero to Apex 0.8.2. Sauvegardez `%LocalAppData%\ZeroToApex\saves` avant d'installer, n'ouvrez plus une carrière mise à jour avec la 0.8.2, puis allez dans **Réglages** → **Assets du jeu** → **Régénérer**. [Versions et mises à jour](FR-Versions-And-Updates)

## Licences de pilote

Depuis la 0.8.3, vous gagnez des licences en courant, de la licence nationale jusqu'aux superlicences, et les pilotes IA en ont besoin aussi. **Profil** → **Licences de pilote** montre ce que vous détenez, ce qui vient ensuite et ce qui va expirer. Une équipe qui ne peut pas vous engager dit quelle licence manque. Les carrières existantes reçoivent les licences que leurs résultats ont méritées. Les championnats de monoplaces d'avant 2015 n'en demandent aucune : achetez la voiture et payez la course. [Glossaire](FR-Glossary) détaille les exigences.

## Paliers Patreon

Les mécènes des paliers supérieurs sont reconnus depuis la 0.8.3. Déconnectez-vous de Patreon dans l'app (**Déconnecter**) et reconnectez-vous pour actualiser votre palier.

## Avant d'installer

Il vous faut Windows 10 ou 11 en 64 bits, et Automobilista 2 acheté sur Steam et lancé au moins une fois pour que le jeu ait écrit son dossier utilisateur. Linux, Proton et le Steam Deck ne sont pas pris en charge et ne sont pas testés. [Configuration requise et compatibilité](FR-Requirements-And-Compatibility) explique pourquoi cette réponse est plus ferme qu'un simple « c'est une application Windows ».

Vous n'avez pas besoin de tous les DLC. Dans **Arbre**, les catégories qui exigent du contenu payant portent une étiquette violette **DLC** ; les autres tournent sur le contenu que le jeu vous a déjà donné. Un circuit manquant n'annule pas une manche, il la déplace, et la carte dans **Course** le signale par **⇄ remplacé** ; une catégorie sans voiture utilisable se verrouille à la place, avec **Nécessite DLC** et le nom du pack. [Les DLC et le contenu manquant](FR-DLC-And-Missing-Content)

Le triple écran est pris en charge. Ce qui bloque une configuration à trois écrans, c'est presque toujours le mode d'affichage derrière, car ces installations sont en général laissées en plein écran et l'étape **Exigence d'affichage** de l'assistant de premier démarrage ne passe au vert que si elle lit une fenêtre sans bordure. **Corrige-le pour moi** règle cela le jeu fermé.

Il arrive que des antivirus réagissent à l'app, parce que vous offrir un mode carrière implique d'attacher une couche au jeu pendant qu'il tourne. Le téléchargement est signé et chaque version publie une liste d'empreintes SHA-256, vous pouvez donc vérifier le fichier avant de le lancer. Si vous décidez de faire une exception, trois dossiers couvrent ce que l'app touche : celui où vous l'avez installée, `%LOCALAPPDATA%\ZeroToApex` et le dossier de votre jeu Automobilista 2. [Installation](FR-Installing) donne l'ordre complet à suivre, à commencer par la quarantaine. L'antivirus a son propre écran, **Le pont AMS2 n'a pas pu démarrer**, il n'est donc jamais la cause d'un délai de lancement dépassé.

Tout ce que fait la carrière est en solo. Votre course est écrite dans le **Custom Race** d'Automobilista 2 et le résultat en est relu : rien de tout cela ne touche aux salons en ligne, et il n'y a ni coopératif ni carrière partagée au programme. [Limites connues](FR-Known-Limitations)

## C'est à l'application de lancer le jeu

Appuyez sur **Jouer**. L'application pose son fichier de liaison dans votre dossier Automobilista 2, démarre le jeu via Steam, et reste en conversation avec lui. Lancer AMS2 vous-même, depuis Steam ou depuis un raccourci, vous donne un AMS2 ordinaire, sans mod : Windows ne lit ce fichier qu'au démarrage du jeu, et un jeu déjà lancé ne peut donc pas être rejoint après coup. Aucun réglage n'y change rien, et le bouton propose **Redémarrer AMS2** à la place. [Se raccrocher à AMS2](FR-Linking-With-AMS2)

Deux réglages du jeu doivent être bons. **Shared Memory** doit être sur **Project CARS 2** dans les options système du jeu, avec un redémarrage ensuite — sans cela, le mod ne voit jamais votre course commencer ni se terminer, et rien n'est arbitré. Et AMS2 doit tourner en fenêtre sans bordure, parce que l'application recouvre la fenêtre du jeu pendant que vous gérez votre carrière et rend l'écran quand vous roulez. L'assistant de premier démarrage vérifie les deux. [Réglages AMS2 obligatoires](FR-Required-AMS2-Settings)

**AMS2 n'a pas démarré à temps.** ne met pas fin à la tentative. L'application attend environ deux minutes, et les causes habituelles sont du côté de Steam : une mise à jour, une compilation de shaders après un correctif du jeu, un disque froid, ou le sélecteur de lancement de Steam resté ouvert en attente d'une réponse que personne ne lui a donnée. Laissez l'application ouverte — elle se raccroche d'elle-même quand le jeu finit par répondre.

**Connexion…** pendant un moment ne veut rien dire en soi, car AMS2 met bien plus que quelques secondes à atteindre son propre menu principal, et plus longtemps encore en VR. Ne le prenez pour un vrai problème qu'une fois le jeu resté un moment sur son menu principal. La seule cause à connaître est qu'une seule copie du jeu peut tenir le lien : avec deux AMS2 ouverts, aucun des deux ne se connecte. [Dépannage](FR-Troubleshooting)

## Préparer la course

Pendant que le mod écrit votre course, ne touchez ni à la souris, ni au clavier, ni au volant, jusqu'à ce que le voile se lève. Un seul de vos clics atterrit dans le même menu et défait tout. Puis lisez la pastille au lieu de la survoler du regard.

| Pastille | Que faire |
|---|---|
| **ALL SET** | Démarrez. Plusieurs valeurs n'apparaissent sur l'écran Custom Race qu'une fois la course chargée : ne « corrigez » donc rien. |
| **CHECK THE SETUP** | Une partie n'est pas passée, et la ligne en dessous nomme les groupes. **CAR** ou **TRACK** là-dedans signifie que la course n'est pas celle qu'annonce votre calendrier. Ressortez et relancez. |
| **SHARED MEMORY OFF** | Cette course ne sera pas arbitrée du tout. Corrigez le réglage dans AMS2 et relancez le jeu avant de rouler. |

Trois choses font qu'une préparation n'aboutit qu'à moitié : un préréglage resté actif dans le jeu, qui filtre la liste des circuits et écrit ses propres règles dans le même écran que celui où le mod écrit ; une voiture ou un circuit que vous avez changé à la main dans les menus du jeu entre deux lancements ; et, en VR, une fenêtre de bureau réduite ou cachée pendant que le mod la pilote. Sur un week-end multiclasse, un **RIVALS** qui se relit différemment est normal — le jeu reprend la main sur la répartition des voitures entre les classes.

Le nombre qui décide du temps que vous allez passer en piste est le gros chiffre sous **DURÉE DE COURSE**, pas l'en-tête de la manche : une manche de six heures à 25 %, cela fait encore une heure et demie. Raccourcir une course du calendrier ne vous coûte rien, car la dotation est celle de la manche quelle que soit la distance parcourue. Les événements spéciaux font exception et le disent sous les boutons. Si le sélecteur est grisé, cherchez la pastille dorée de verrouillage dans l'en-tête : **ASSESSMENT: ALL FIXED**, **TRYOUT: TEAM CAR** et un remplacement accepté figent la longueur, tandis que **SET BY CONTRACT** et **LIVRÉE DU CHAMPIONNAT** ne la figent pas. [Météo et format de course](FR-Weather-And-Race-Format) · [L'écran de préparation de course](FR-Pre-Race)

## Des résultats qui n'arrivent pas, et des résultats qui se lisent mal

Franchir la ligne et quitter la course sont deux étapes différentes, et l'application attend la seconde. Lisez le titre de l'écran d'attente : **Course lancée** veut dire que la course n'est pas encore arbitrée, **Course enregistrée** veut dire que votre résultat existe et qu'il attend que vous quittiez la session pour revenir au menu principal du jeu.

Une course qui n'a pas compté du tout, c'est presque toujours **Shared Memory**. Avant le départ, la pastille dans le jeu aurait affiché **SHARED MEMORY OFF**. L'autre cause, c'est une course qui n'est pas celle que l'application avait préparée : changez le circuit ou la classe dans les menus du jeu après que le mod a écrit votre course et le résultat est jeté. Cela vaut aussi pour la course d'étalonnage, ce qui explique qu'elle puisse être redemandée après que vous l'avez courue.

Rentrer au garage est un abandon : vous obtenez donc **DNF** plutôt que la place que vous occupiez. Si vous avez fini plus tôt, servez-vous du **Simulate to end** du jeu avant de quitter la session. Les pénalités ne sont pas lues du tout : le mod surveille les contacts, les tours invalidés, les drapeaux noirs et les dégâts, une pénalité pour excès de vitesse dans la voie des stands ne vous atteint donc que par la position à laquelle vous terminez, et une pénalité en temps ajoutée par le jeu après le drapeau arrive trop tard pour être vue. [Lire vos résultats](FR-Reading-Your-Results) · [Limites connues](FR-Known-Limitations)

**P0** et zéro point dans un championnat que vous avez rejoint n'est pas une saison effacée. **MY CHAMPIONSHIPS** imprime votre place dans le tableau de la série, et vous n'êtes pas dans ce tableau tant qu'une manche n'a pas été arbitrée. Dans **Temps**, un tiret dans **GAP** veut dire « pas d'écart fiable ici » et jamais « doublé », et le journal garde vos 80 dernières courses. [Championships](FR-Championships) · [Temps de course](FR-Times)

## L'argent

Vous démarrez avec 20 000 crédits. Être à sec ne met pas fin à une carrière : le solde ne peut pas passer sous zéro, le bouton de lancement devient **Need · Cr N** et ne fait tout simplement rien, et la prime d'assurance de saison est sautée plutôt que prélevée, puis prise plus tard quand vous pouvez la couvrir.

Vous pouvez vendre les voitures que vous possédez, depuis **Garage**. Une voiture se vend pour une part de son prix qui baisse avec la distance que vous avez courue avec elle, et elle rapporte selon ce que vous l'avez payée. Vous ne pouvez pas vendre une voiture engagée dans une course non encore soldée, la seule voiture couvrant un contrat actif, ni un cadeau. Les voitures achetées avant la 0.8.3 se revendent à l'ancienne.

La boutique de sponsors n'est pas un onglet. C'est une étape après **Résultats**, et elle ne s'ouvre que si vous terminez dans les trois premiers de votre catégorie. Celle que vous avez quittée vous attend : **Sponsors** affiche **Boutique en attente de ta dernière course — Ouvrir** tant que vous ne l'avez pas utilisée. [La boutique de sponsors](FR-Card-Shop) · [Les cartes de sponsors](FR-Sponsor-Cards)

On confond deux factures. La **Dégâts (franchise)** de **Résultats** est votre franchise sur les réparations du week-end, et elle grandit avec la violence du choc. L'**Insurance premium** de **Season end** est la prime annuelle, facturée pour vos contrats au changement d'année.

Une série qui semble ne rien rapporter a en général un problème de voiture plutôt qu'un problème de primes. Les catégories d'époque et les prototypes de pointe courent avec de maigres bourses exprès : la location peut y coûter plus que ne rapporte une victoire, et la même série devient rentable avec une voiture à vous. Le même calcul vaut la peine avant un événement spécial. [L'argent](FR-Money) · [Les événements spéciaux](FR-Special-Events)

## Contrats, offres et calendrier

Il n'y a pas d'onglet Market ni de table de négociation. Tout ce qui concerne les volants vit dans le **Paddock**, en quatre onglets : **Offres** (ce qu'une équipe propose, vous signez ou refusez), **Pilote recherché** (les volants libres auxquels vous postulez face à d'autres candidats), **Mes contrats** et **Le paddock**.

Postuler vous met sur une liste restreinte et l'équipe décide après deux de vos courses ou trois semaines, au premier des deux. Si elle demande un essai, le remporter vous donne le volant. Un refus nomme la raison, y compris une licence manquante.

Chaque championnat ouvre sa propre fenêtre de transferts à trois manches de la fin et la ferme deux semaines après sa dernière manche. Votre première saison commence avec des offres après la course de calibration.

L'horloge n'avance que quand vous la faites avancer, et elle ne recule jamais. S'inscrire à une manche située à des semaines de là fait avancer le temps jour par jour, après une confirmation qui vous indique les manches que vous perdrez et les offres qui expirent en route. **Avancer le temps** propose aussi **+1 jour** et **+1 semaine**.

Sauter une manche d'une série sous contrat compte comme un forfait, jusqu'à trois : l'alerte indique combien vous en avez, et à la limite l'équipe rompt le contrat, facture la clause de rupture et vous retire de la réputation. Rejoindre en cours de saison ferme les manches précédentes sans les compter. Deux manches le même jour sont en conflit. Sous contrat, la voiture et la livrée sont celles de l'équipe, signalées par **SET BY CONTRACT** sur l'écran d'avant-course. [Contrats](FR-Contracts) · [The Driver Market](FR-The-Driver-Market) · [L'horloge et le calendrier](FR-The-Clock-And-The-Calendar)

## L'IA, et le plateau autour de vous

Le **Rythme de carrière**, le choix Facile / Normal / Difficile que vous faites à la création de la carrière, met à l'échelle l'argent, la REP et l'XP gagnés d'un quart dans un sens ou dans l'autre. Il ne touche pas à l'IA. Vous pouvez le changer plus tard dans **Réglages**, et il s'applique à partir de votre prochain résultat.

Le niveau d'IA est un bloc à part dans **Réglages**, sur l'échelle 70 à 120 propre à AMS2. **Moyenne** ne descend jamais sous 80 parce que 80 est le bas de sa plage ; **Facile** est le préréglage qui tourne en dessous, et **Adaptive** comme **Fixed** descendent jusqu'à 70. Sur un préréglage, le nombre vient du niveau de la série où vous entrez : une série de bas niveau reste donc douce quelle que soit la hauteur de la plage — **Fixed** est le mode qui applique exactement le nombre que vous tapez, partout. Rien dans le changement d'année ne relève tout cela.

Sur **Adaptive**, le grand nombre de la fiche est votre niveau — la moyenne de vos catégories plus votre **Manual trim** — tandis qu'une course tourne au nombre propre à cette catégorie, ce qui explique que l'application et le jeu puissent diverger. Survolez le nombre et lisez **PAR CATÉGORIE**.

L'agressivité sur **Basse** ne désarme pas le plateau. Elle abaisse la vigueur avec laquelle tout le monde attaque et défend ; le rival écrit comme agressif reste la voiture la plus agressive en piste, et au-dessus de **Moyenne**, le jeu aplatit tous les pilotes sur la même valeur. Une course ignore le réglage entièrement : un **TEST DE SUPERLICENCE** (le test de superlicence) tourne toujours au maximum. [Difficulté et IA adaptative](FR-Difficulty-And-Adaptive-AI)

Quand les grilles de pilotes changent, l'app les recharge dans le jeu en cours, y compris après avoir quitté une course prématurément. Elle ne demande un redémarrage que si cela échoue, avec **Les grilles en piste sont dépassées** et un bouton **Redémarrer AMS2**. Si vous ne reconnaissez aucun nom, la grille a été jetée plutôt que laissée périmée, et la cause habituelle est un pack de livrées qui a renommé les peintures vers lesquelles elle pointe. Vos propres fichiers d'IA personnalisée ne sont jamais détruits : la première fois que le mod touche à une catégorie, il met votre fichier de côté et le conserve, et **Restaurer les originaux** vous les rend tous. Cette restauration tient jusqu'au prochain lancement, car **Jouer** réécrit les grilles. [Rivaux et grilles](FR-Rivals-And-Grids)

## Contenu, skins et événements

Une voiture qui disparaît du **Garage** la première fois que vous vous raccrochez n'a pas été supprimée. Tant qu'AMS2 n'a pas tourné une fois aux côtés de l'application, rien n'est filtré ; la première lecture de votre installation retire ce que vous ne pouvez pas utiliser. **Réglages** → **Contenu et DLC** → **Gérer** nomme le pack et laquelle des trois raisons s'applique — **Non détecté**, **Pas sur ton compte Steam**, ou une ligne que vous avez vous-même mise sur **Non**. [Garage](FR-Garage) · [Les DLC et le contenu manquant](FR-DLC-And-Missing-Content)

Un pack de skins qui refuse d'afficher **INSTALLÉ** est jugé sur les peintures qu'il retrouve dans votre jeu, pas sur le fichier que vous avez déposé. Relancez AMS2 d'abord, car le jeu ne lit les livrées qu'au démarrage. Avoir 7-Zip installé ne compte que pour le déballage de l'archive, et l'application le dit franchement quand il manque. [Skins](FR-Skins) · [Les livrées et les packs de skins](FR-Skins-And-Liveries)

Les événements spéciaux tournent à l'horloge du monde réel, pas à votre date de carrière : avancer l'horloge n'en ouvre ni n'en ferme aucun. Seule une carte **LIVE** est cliquable ; **NEEDS {PRODUCT}** veut dire que l'événement tourne sur du contenu que vous ne possédez pas et il s'ouvre tout seul dès que vous le possédez ; un voile hachuré **CONTENU SUPPORTER** vous envoie sur Patreon au lieu de vous mettre en course. Les crédits sont la seule récompense annoncée à l'avance — la dotation en **REP** apparaît sur **Résultats**, et l'**XP** est faible exprès, car un événement est arbitré comme une course d'entrée de gamme. [Les événements spéciaux](FR-Special-Events)

## Dans le casque

Deux réglages sont souvent confondus. **Mode de lancement du jeu** est celui qui démarre le jeu en VR — **Écran plat** ou **VR**, avec le choix du runtime à côté : **SteamVR**, **Oculus VR** ou **Choisir dans Steam**. **Panneau overlay VR** est autre chose : le panneau flottant qui montre l'application à l'intérieur du casque. Désactiver le panneau ne vous empêche pas de jouer en VR, et l'activer n'est pas ce qui fait fonctionner la VR.

Le panneau démarre quand vous appuyez sur **Jouer**, pas quand vous ouvrez l'application : l'ordre qui fonctionne est donc d'appuyer sur **Jouer**, puis de mettre le casque pendant que le jeu charge. Il se déploie dans les menus et se rétracte quand vous roulez, et rien ne le fait revenir tant que vous êtes en piste. **Choisir dans Steam** est la voie dont a besoin la compensation pour cockpit dynamique, et elle n'arme rien dans le casque, parce que l'application ne peut pas savoir quelle option vous avez cliquée dans le sélecteur de Steam. [Jouer en VR](FR-Playing-In-VR) · [Naviguer sans souris](FR-Navigating-Without-A-Mouse) · [Dépannage de la VR](FR-VR-Troubleshooting)

## Votre sauvegarde, les mises à jour et l'aide

Votre carrière vit dans `%LOCALAPPDATA%\ZeroToApex`, pas dans votre sauvegarde AMS2, et les mises à jour n'y touchent jamais. Vous pouvez tenir trois carrières à la fois, une par emplacement, chacune avec son argent, ses contrats et sa difficulté par catégorie. Sauvegardez-en une en fermant le jeu et en copiant son dossier hors du dossier des sauvegardes. [Où vit votre sauvegarde](FR-Where-Your-Save-Lives)

L'application vérifie s'il existe une nouvelle version à chaque ouverture. **Plus tard** masque ce panneau jusqu'à la prochaine ouverture de l'application plutôt que de refuser définitivement, et **Installer maintenant** télécharge, installe et redémarre l'application pour vous. Relancez AMS2 ensuite également, pour que le jeu relise les grilles. [Versions et mises à jour](FR-Versions-And-Updates)

La désinstallation laisse vos carrières tranquilles, sauf si vous cochez **Delete the application data** sur la page de confirmation du désinstalleur. Elle remet vos fichiers d'IA d'origine en place et retire le fichier par lequel elle se charge ; ce à quoi elle ne touche délibérément pas, c'est le dossier de livrées du jeu, parce que ces peintures sont du contenu de jeu et que les packs d'autres personnes y vivent aussi. [Mise à jour et désinstallation](FR-Updating-And-Uninstalling)

L'app est disponible en treize langues : anglais, espagnol, allemand, français, italien, portugais (Portugal et Brésil), russe, coréen, chinois simplifié, turc, polonais et hongrois. Choisissez la vôtre avec le drapeau de la barre supérieure. [Aider dans votre langue](FR-Helping-With-Your-Language) explique comment corriger une traduction ou en ajouter une.

Quand vous signalez quelque chose, les fichiers à joindre sont ceux qui se trouvent derrière **Réglages** → **Support** → **Voir le journal**, et la version à citer est dans **Réglages** → **Mises à jour**, à la ligne **Current version:**. Chaque tentative de lancement, chaque mouvement d'argent, chaque changement de difficulté et chaque lien perdu sont inscrits dans ce dossier. [Signaler un bug](FR-Reporting-A-Bug)

## Si quelque chose cloche

- **« Je gagne toutes les courses sans rouler et les résultats ont l'air faux »** — **Simulation de course (debug)** est activé. Cherchez la pastille ambre **SIM** dans la barre du haut ; le réglage est dans **Réglages** → **Préférences de l'app**, avec un double sur l'écran **Jouer**.
- **« Mes onglets ont disparu »** — ils se masquent tant qu'une course est lancée. **Précédent** vous ramène à l'**Accueil** (l'onglet d'accueil), et ils reviennent une fois le résultat rentré.
- **« Je suis coincé sur l'écran d'avertissement »** — il ne bloque jamais : il décompte et lance la course lui-même, et **Continuer** le saute. Ce qui est bloqué se trouve derrière, dans le jeu.
- **« J'ai eu un DNF pour une course où je ne me suis jamais inscrit »** - vous y étiez inscrit. Un contrat vous inscrit à la saison pour laquelle vous signez.
- **« Deux courses à quelques jours d'écart et l'application parle de télescopage »** — une manche occupe son week-end, pas seulement sa date, et plus la catégorie est grande, plus elle prend de week-end.
- **« Je ne peux plus choisir ma livrée »** — un contrat fixe la voiture et la peinture. L'en-tête d'avant-course affiche **SET BY CONTRACT**.
- **« Le classement me compte deux fois »** - les tableaux sont classés sous le nom que le jeu renvoie, pas celui de votre fiche de pilote. Après un changement de nom, le mod fusionne vos lignes ; voir [Limites connues](FR-Known-Limitations).
- **« J'ai la superlicence et les manches sont toujours verrouillées »** - ce championnat a aussi une grille fermée. La licence l'ouvre ; le volant vient quand même d'un contrat. [Superlicences](FR-Superlicenses)
- **« Une manche du calendrier refuse le clic »** — cherchez **Sur invitation**, **Nécessite une superlicence**, **Nécessite DLC** ou **Une course par jour** sur la fiche.
- **« P4 est classé sous P3 »** — c'est normal. Les classes de prototypes se comptent à rebours : P4 est donc celle d'entrée. Lisez le niveau dans la colonne, dans **Arbre**.
- **« Toutes les voitures se ressemblent dans l'application »** — les photos de voitures sont construites à partir de votre propre copie du jeu et vous avez sauté cette étape. **Réglages** → **Assets du jeu** → **Régénérer**.
- **« Il y a une voiture de sécurité à chaque course »** — **Safety car / Full Course Yellow** est sur **Oui** par défaut et impose la règle sur tout le calendrier. **Non** la retire.
- **« Mes pneus ne s'usent jamais »** - **Usure des pneus** sur **Hérité** signifie que c'est votre propre réglage Automobilista 2 qui s'applique. Sur **Oui**, le mod met l'usure à l'échelle pour les courses plus courtes.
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

_Zero to Apex 0.8.3 - page reviewed 2026-12-22._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
