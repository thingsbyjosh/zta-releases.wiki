# Réglages

L'écran derrière l'engrenage : la force de l'IA, ce qui est écrit dans chaque course, les carrières existantes et tout ce que l'app retient de votre PC.

## Comment y arriver

**Réglages** est l'icône d'engrenage à côté de vos crédits, pas un onglet de la rangée, et il n'existe que tant que l'app est reliée à Automobilista 2. Avant cela, il n'y a que l'écran Jouer : un contrôle introuvable est peut-être simplement un écran en arrière — voir [Se raccrocher à AMS2](FR-Linking-With-AMS2).

L'écran est une longue colonne défilante, titrée **SETTINGS** avec l'intitulé **Difficulté** et la ligne *Sets the overall challenge*, qui règle le niveau de défi général. Il n'y a aucun bouton d'enregistrement nulle part : chaque bouton écrit au moment où vous le pressez.

## Les blocs, dans l'ordre

| Bloc | Ce qu'il décide | Appartient à |
|---|---|---|
| **Difficulté** | Le niveau d'IA auquel vos courses se disputent | la carrière |
| **Agressivité de l'IA** | L'agressivité des rivaux en attaque et en défense | la carrière |
| **Réglages de course** | Ce que le mod écrit dans Custom Race pour chaque course | la carrière |
| **Partager mes courses** | Si vos résultats quittent votre PC | la carrière |
| **Préférences de l'app** | Focus, mode de lancement, arguments de lancement, taille de l'interface, simulation, tutoriel | l'installation |
| **Profil de pilote** | Votre nom, votre sexe, votre nationalité, votre date de naissance | la carrière |
| **Profils** | Vos trois carrières | — |
| **Contenu et DLC** | Les packs que le mod traite comme si vous les possédiez | l'installation |
| **Manette / volant** | La navigation dans l'application sans souris | l'installation |
| **Performance** | **Max. de voitures en piste** | l'installation |
| **Assets du jeu** | Les photos de voitures et les plans de circuits | l'installation |
| **Support** | **Voir le journal** | — |
| **Mises à jour** | Votre version, et l'installation de la suivante | — |
| **Compte** | Votre liaison Patreon | l'installation |

Tout ce qui est marqué *carrière* fait partie de la sauvegarde : vos trois carrières peuvent donc chacune avoir les leurs. Tout ce qui est marqué *installation* est partagé par toutes et survit à la suppression de toutes vos carrières. [Où vit votre sauvegarde](FR-Where-Your-Save-Lives) montre dans quel fichier chacun atterrit.

Deux blocs peuvent manquer complètement : **Partager mes courses** et **Contenu et DLC** n'apparaissent que si le mod chargé dans le jeu est aussi récent que l'application. Si vous avez mis l'application à jour mais qu'AMS2 tourne encore avec une version plus ancienne, fermez le jeu et relancez-le.

## Difficulty

Six cartes — **Facile**, **Moyenne**, **Difficile**, **Extreme**, **Adaptive** et **Fixed** — et vous en choisissez une. La carte sélectionnée déploie ce dont elle a besoin : **Adaptive** fait apparaître un **Manual trim** avec des boutons moins et plus et un lien **Voir plus**, **Fixed** fait apparaître un curseur. Les deux affichent le nombre d'IA en grands caractères à côté d'un `/ 120`.

Survoler ce nombre en mode **Adaptive** ouvre **PAR CATÉGORIE**, une ligne par catégorie. **Voir plus** ouvre **Difficulté par catégorie**, un panneau latéral avec la règle de 70 à 120, un cadenas sur chaque ligne et un interrupteur **Tout verrouiller** en haut. Échap ou un clic à l'extérieur le referme.

Tout ce bloc est traité par [Difficulté et IA adaptative](FR-Difficulty-And-Adaptive-AI) : quel mode va où, ce qu'une course apprend au mode adaptatif, et ce qu'un cadenas fige ou ne fige pas.

Les descriptions des cartes mentionnent les aides, les dégâts et les pénalités. Ignorez cette partie : le mod ne les écrit jamais, dans aucun mode. Elles restent exactement là où vous les avez réglées dans les options d'AMS2.

## AI aggression

Cinq boutons : **Auto**, **Basse**, **Moyenne**, **Haute** et **Max**, sous la ligne *L'intensité d'attaque et de défense des rivaux*, l'agressivité des rivaux en attaque et en défense.

**Auto** ne dépasse jamais **Moyenne**, à aucun niveau de l'échelle des catégories, et c'est délibéré : au-delà de **Moyenne**, le jeu remplace le caractère propre de chaque rival par une valeur unique pour tout le plateau, et la grille cesse de se comporter comme un ensemble d'individus. Les tests de superlicence font exception, et l'application le dit — *gate qualifiers always run at maximum*, les épreuves d'accès se courent toujours au maximum. Le raisonnement est sur [Difficulté et IA adaptative](FR-Difficulty-And-Adaptive-AI).

## Race setup

Une seule ligne avec un bouton **Open** qui prend tout l'écran. À l'intérieur, quatre blocs : **Auto ou Hérité** champ par champ (**Heure de départ**, **Progression du temps**, **Type de départ**, **Règles de pit stop**, **Difficulté de l'IA**, **Essais et qualifications**), **Multiplicateurs automatiques** pour l'usure des pneus et la consommation, **Safety car / Full Course Yellow** en **Oui**, **Non** ou **Hérité**, et **Météo** avec sa **Source météo** et la grille d'images des météos que vous autorisez. **← SETTINGS** en haut à gauche vous ramène.

Tout ce qui s'y trouve relève de [Météo et format de course](FR-Weather-And-Race-Format). La ligne à retenir est la note sous le premier bloc : ces réglages s'appliquent aux courses du calendrier ; la course d'étalonnage, les essais contractuels et les événements spéciaux utilisent toujours leur propre configuration ; et **Hérité** signifie que le jeu conserve ce que ce champ valait la dernière fois dans Custom Race.

### Rythme de carrière

Sous la ligne **Réglages de course** figure le **Rythme de carrière** : **Facile**, **Normal** ou **Difficile**, avec un pourcentage. Vous le choisissez à la création de la carrière et pouvez le changer ici quand vous voulez ; il s'applique à partir de votre prochain résultat.

Ce qu'il fait est écrit à côté : *Ajuste l'argent, la REP et l'XP que tu gagnes. Tu peux le changer dans les Réglages quand tu veux ; ce que tu as déjà gagné reste tel quel. Il ne change pas l'IA en piste : elle s'ajuste d'elle-même à ton rythme.*

La REP de cette phrase, ce sont vos points de réputation, affichés dans **Résultats**. Le nombre à quatre chiffres sous votre nom, étiqueté **COTE**, est autre chose. [Glossaire](FR-Glossary) expose les deux.

## Share race data

Deux boutons, **Oui** et **Non**, sur la ligne **Envoyer mes courses** : *Classe, circuit, réglages de lancement, résultat et temps au tour de chaque course. Jamais ton nom ni rien sur ton PC.* Autrement dit la classe, le circuit, les réglages de lancement, le résultat et les temps au tour de chaque course — jamais votre nom, ni quoi que ce soit sur votre PC.

C'est la même question que l'application a posée une fois, avant votre premier **Jouer**. La modifier ici revient à modifier cette réponse. Désactivez-la et les courses en file d'attente faute de connexion sont supprimées au lieu d'être envoyées ; laissez-la active et une course disputée hors ligne part d'elle-même au retour de la connexion.

## App preferences

Ces lignes sont mémorisées entre les sessions et partagées par toutes les carrières. **Arguments de lancement** vous permet de passer vos propres arguments à AMS2 quand l'app le lance, par exemple `-vrnomirror` ; ils s'appliquent aux lancements sur écran plat, et la VR et la boîte de dialogue Steam les ignorent.

| Ligne | Options | Ce qui change |
|---|---|---|
| **Changement de focus auto** | **Automatique** / **Manuel** | Si AMS2 est mis au premier plan au lancement d'une course et si l'application revient à la fin. En **Manuel**, vous pilotez les fenêtres vous-même avec les boutons en haut à droite. |
| **Rappel avant la course** | **Oui** / **Non** | Le panneau ambre « ne touchez à rien » qui décompte pendant que le mod parcourt les menus du jeu. C'est le seul endroit où le rappeler après avoir coché *don't show this again* sur le panneau lui-même. |
| **Mode de lancement du jeu** | **Écran plat** / **SteamVR** / **Oculus VR** / **Choisir dans Steam** | La façon dont **Jouer** lance le jeu. Les deux options VR sont marquées **Expérimental**. Ne s'applique que lorsque l'application lance AMS2 ; si le jeu tourne déjà, **Jouer** s'y relie simplement. |
| **Taille de l'interface** | 90% / 100% / 110% / 125% / 150% | Agrandit le contenu dans la même fenêtre. Effet immédiat. Ctrl + et Ctrl - font la même chose, et Ctrl 0 revient à 100 %. |
| **Simulation de course (debug)** | **Oui** / **Non** | Voir ci-dessous. |
| **Tutoriel de l'interface** | **Revoir** | Rejoue depuis zéro toutes les bulles guidées, sur chaque écran. Elles sont mémorisées par installation : une nouvelle carrière ne les rejoue donc pas d'elle-même. |

**SteamVR** et **Oculus VR** ne sont pas deux noms pour la même chose : l'un lance le mode OpenVR du jeu et l'autre son mode Meta/Oculus natif, et celui qui vous convient dépend du branchement de votre casque. **Choisir dans Steam** ouvre le sélecteur de lancement de Steam, seule route vers l'entrée OpenXR du jeu. Le panneau affiché dans le casque, sa taille, sa distance et sa touche de confirmation ne sont pas ici : ils vivent à côté du bouton **Jouer**. Voir [Jouer en VR](FR-Playing-In-VR).

### Race simulation (debug)

C'est l'interrupteur derrière les résultats que vous n'avez pas pilotés.

Quand il est actif, presser **Course** ne lance rien dans le jeu. Le mod invente le résultat en quelques secondes — presque toujours une victoire ou un podium, parfois le milieu de peloton, la queue ou un abandon — et le règle par le chemin normal : l'argent, la **REP**, l'**XP**, les points de championnat, les classements et l'entrée dans **Temps** sont tous inscrits dans votre carrière exactement comme le ferait une vraie course. La description de la ligne le dit : la course n'est pas lancée dans le jeu, le mod fabrique le résultat en quelques secondes (presque toujours un podium, mais l'échec est possible) pour vous permettre de tester la progression de carrière.

Trois éléments à l'écran signalent qu'il est actif, et ils sont là précisément pour que personne ne joue une saison entière sans s'en apercevoir :

- La ligne elle-même passe à l'ambre, titre compris.
- Une pastille ambre **SIM** se place dans la barre supérieure, à gauche de vos crédits, sur tous les écrans.
- L'écran d'attente après le lancement affiche **Simulation de la course…** — le mode simulation est actif, il n'y a rien à piloter, le résultat sera généré en quelques secondes — au lieu de l'écran habituel, et l'application ne s'efface pas pour laisser le jeu prendre l'écran.

Cet interrupteur existe pour tester la progression de carrière sans y passer une heure par course. Il est désactivé par défaut, et c'est le même que le bouton **Race simulation: ON / OFF** de l'écran de lancement — désactiver l'un désactive l'autre. L'application retient le choix et le pousse au jeu à chaque liaison, ce qui explique qu'une carrière où vous l'avez activé il y a des semaines simule encore aujourd'hui.

Le désactiver empêche la prochaine course d'être inventée. Cela ne revient pas en arrière pour effacer celles déjà réglées : elles restent dans la sauvegarde comme n'importe quel autre résultat, et le championnat autour d'elles a bougé aussi. Si vous voulez un parcours propre, créez un nouveau profil.

## Driver profile

Une ligne et un bouton **Modifier le profil**, qui ouvre la même fiche que celle remplie à la création du pilote : nom, sexe, nationalité, date de naissance. Le champ de nationalité est un champ de recherche qui accepte un code pays ou le nom en anglais ou en espagnol.

La modification n'est pas destructrice — *Your credits, calendar and career progress are untouched*, vos crédits, votre calendrier et votre progression ne sont pas touchés. Un nom qui appartient déjà à un pilote de la grille est refusé, avec **Ce nom appartient à un pilote de la grille. Choisis-en un autre.** Voir [Créer votre pilote](FR-Creating-Your-Driver).

## Profiles

Vos carrières, trois au maximum, avec la note *Plusieurs carrières en même temps : chaque profil garde sa propre sauvegarde* : plusieurs carrières en parallèle, chaque profil conservant sa propre sauvegarde.

Chaque ligne est une carrière. Celle que vous jouez porte un point et **ACTIF** et n'a aucun bouton ; les autres proposent **Switch** et **Supprimer**. Supprimer demande deux pressions : la première fait passer le bouton au rouge et le change en **Suppression définitive ?**, et seule la seconde supprime. Laissez passer quelques secondes et il se désarme tout seul, et armer une autre ligne désarme la première. Il n'y a pas d'annulation.

La ligne en pointillés, en bas, en crée une : un nom, puis **Carrière** ou **Sandbox**, puis **Créer**.

- **Carrière** — *Carrière normale : tu commences comme rookie, avec la prise en main complète.* Carrière normale : vous démarrez débutant, avec toute la mise en route.
- **Sandbox** — *Sandbox : tout débloqué dès le départ, plus 10 000 000 CR. Pas de course de calibration.* Bac à sable : tout est débloqué dès le départ, avec 10 000 000 CR et sans course d'étalonnage. Une carrière bac à sable porte un badge **SANDBOX** sur sa ligne pour le reste de sa vie.

À trois carrières, le bouton **Créer** se grise et la ligne en dessous passe à l'ambre : **Max 3 profiles — delete one to add another.**

Changer de profil ou en créer un réécrit les grilles IA, d'où l'apparition d'une bannière ambre **Redémarrer AMS2** : les grilles ont été régénérées pour ce profil, relancez AMS2 pour les appliquer. Les grilles en piste sont celles que le jeu a lues à son démarrage : tant que vous ne le relancez pas, vous affrontez les rivaux de la carrière précédente. **Compris** referme la bannière. Supprimer une carrière ne la déclenche pas : rien n'a changé dans la grille que vous courez.

## Content & DLC

Une ligne avec un bouton **Gérer** qui ouvre la liste de tous les packs AMS2, chacun étiqueté **Pack de circuits**, **Pack de voitures** ou **Voitures et circuits**, et chacun avec trois boutons : **Auto**, **Oui** et **Non**.

**Auto** suit ce que le mod trouve dans votre installation, et la ligne sous le nom du pack vous dit ce que cela a donné — **Détecté** ou **Non détecté**, puis **activé par détection** ou **désactivé par détection**. **Oui** et **Non** sont vos propres décisions et tiennent bon à travers les mises à jour du jeu et les nouvelles détections.

Mettre un pack sur **Non** fait se comporter tout le mod comme si vous ne le possédiez pas : ses voitures cessent d'apparaître sur les grilles, ses séries se verrouillent, et les manches sur ses circuits sont déplacées vers un circuit de remplacement. C'est à cela que ça sert : voir ce que voit un ami qui n'a pas ce pack, ou forcer un remplacement que vous préférez. [Les DLC et le contenu manquant](FR-DLC-And-Missing-Content) traite de l'allure de ces remplacements vus depuis le calendrier.

Un pack absent de votre compte Steam porte un **Pas sur ton compte Steam** ambre et son bouton **Oui** ne peut pas être pressé : le mod ne fera pas courir du contenu que le compte n'a pas acheté. **Non** et **Auto** fonctionnent quand même dessus.

Si le mod n'a pas encore lu les catalogues du jeu, une ligne ambre le signale : **En attente du catalogue du jeu — lance AMS2 une fois pour détecter ton contenu.** La détection met quelques secondes à se stabiliser après le démarrage du jeu : si la liste semble fausse juste après le lancement, fermez-la et pressez **Gérer** de nouveau — elle est relue à chaque ouverture.

## Controller / wheel

Le sous-titre est le résumé : *Navigate the app with the D-pad or stick; A to select, B to go back, LB/RB switch tabs.* La croix directionnelle ou le stick pour se déplacer, A pour valider, B pour revenir, LB/RB pour changer d'onglet.

**Périphériques détectés** liste ce que l'application voit réellement, une ligne par périphérique, avec son nombre de boutons et d'axes et l'étiquette en direct de ce que vous êtes en train de presser — **Button 3**, **Axis 9 (-0.71)**. Cette colonne en direct est le diagnostic : si elle bouge, le périphérique atteint bien l'application.

Une liste vide ne veut pas dire que votre manette est cassée, et l'application le dit : aucun périphérique n'est détecté tant que vous n'avez pas pressé un bouton avec cette fenêtre au premier plan, car le navigateur ne révèle rien avant. Le compteur en haut à droite du bloc affiche **Aucune manette** jusque-là, puis **Manette connectée**.

**Contrôle à la manette**, **Oui** / **Non**, active la navigation au focus. Activez-le et sélectionnez un périphérique dans la liste : huit actions réassignables apparaissent en dessous — **Up**, **Down**, **Left**, **Right**, **Sélectionner / valider**, **Précédent**, **Onglet précédent**, **Onglet suivant**. Pressez-en une et elle affiche **Appuie sur un bouton…** jusqu'à ce que vous pressiez quelque chose sur ce périphérique ; pressez la même ligne à nouveau pour annuler. La croix directionnelle d'un volant arrive sous forme d'axe et elle est acceptée.

Chaque périphérique garde ses propres affectations et tous fonctionnent en même temps : un volant et une manette sur le même PC ne se disputent donc pas la main. Un périphérique doté de ses propres affectations est marqué **personnalisé** dans la liste, et **Réinitialiser par défaut** ne réinitialise que celui qui est sélectionné.

Le clavier est indépendant et toujours actif, interrupteur ou pas : les flèches déplacent le focus, Entrée valide, Échap revient en arrière, et Q et E changent d'onglet. Les onglets sont délibérément hors de portée des flèches. Voir [Naviguer sans souris](FR-Navigating-Without-A-Mouse).

## Performance

Un seul réglage : **Max. de voitures en piste**, avec **Sans limite**, **32**, **24**, **20** et **16**.

Les grilles plus grandes sont ramenées à ce nombre ; les plus petites sont laissées telles quelles, et un week-end multiclasse répartit la limite entre ses classes. C'est un réglage qui concerne votre PC plutôt qu'une carrière : les trois carrières le partagent donc.

Il ne s'applique pas en plein vol. La mention en petits caractères indique **Applies the next time you launch the game**, et dès que vous le changez, la ligne passe à l'ambre et énonce le piège : la nouvelle limite est enregistrée, AMS2 la lit à son démarrage, et si le jeu est ouvert en ce moment, il faut le relancer pour courir avec cette limite. La façon dont la grille est remplie jusqu'à ce nombre relève de [Rivaux et grilles](FR-Rivals-And-Grids).

## Game assets

Les photos de voitures et les plans de circuits que l'application vous montre sont générés depuis votre propre installation d'AMS2 au premier lancement. **Régénérer** relance cette opération : à faire après une mise à jour d'AMS2 pour récupérer les nouvelles voitures et les nouveaux circuits ; les images existantes sont conservées, seules les manquantes sont créées.

**Faites ceci après la mise à jour vers AMS2 1.7.0.** Sans cela, les photos des nouvelles voitures et des nouveaux circuits ne s'affichent pas. Quand vos photos et données du jeu viennent d'une version plus ancienne d'AMS2, un avis fixe avec un bouton **Régénérer** apparaît sur l'Accueil et dans **Réglages**.

Il affiche **Generating… 12/340** pendant le travail et se termine par un décompte des images créées, des échecs et de celles qui existaient déjà. Deux échecs s'expliquent d'eux-mêmes au lieu d'afficher un code d'erreur : l'étape d'extraction a besoin du Runtime .NET 64 bits et indique où le récupérer s'il manque, et elle vous dit de réinstaller si l'outil d'extraction livré avec l'application a été endommagé ou mis en quarantaine par un antivirus.

## Support

**Journal d'activité**, et un bouton **Voir le journal** qui ouvre `%LOCALAPPDATA%\ZeroToApex\logs` dans l'Explorateur. Ce dossier contient les fichiers à joindre lorsque vous signalez un problème : courses, achats, changements de difficulté, actions de l'application, et le chemin exact de toute image qui n'a pas pu être chargée.

Le bouton ouvre le dossier même si rien n'y a encore été écrit. Le même bouton **Voir le journal** est sur l'écran **Jouer**, pour les cas où AMS2 ne se relie pas et où **Réglages** ne peut pas être ouvert. [Signaler un bug](FR-Reporting-A-Bug) dit quel fichier est quoi et quoi envoyer.

## Updates

**Current version:** avec votre numéro de version, et un bouton qui change selon l'état.

| Ce que dit la ligne | Ce qu'est le bouton |
|---|---|
| **Vérification…** | **Chercher des mises à jour**, désactivé |
| **Tu es à jour** | **Chercher des mises à jour** |
| **Version 0.8.3 disponible** | **Installer maintenant** |
| **Downloading… 47%** | **Chercher des mises à jour**, désactivé |
| **Redémarrage pour mettre à jour…** | **Chercher des mises à jour**, désactivé |
| **Update error:** avec la raison | **Chercher des mises à jour** |

Quand une mise à jour est disponible, un résumé **Quoi de neuf** s'ouvre en dessous, avec un titre par changement et un compteur de changements ; **Voir le détail** déplie le paragraphe derrière chaque titre et **Titres seulement** les replie. C'est le même résumé que l'application vous montre au démarrage. **Installer maintenant** télécharge et redémarre l'application pour l'appliquer. Voir [Mise à jour et désinstallation](FR-Updating-And-Uninstalling).

## Account

L'état de votre liaison Patreon, et le bouton pour la changer. La ligne affiche l'un de ces états : **Non connecté**, **En attente de Patreon dans ton navigateur…**, **Connected · Free** / **Supporter** / **Supporter Plus**, **Session expirée — reconnecte-toi**, ou **Account error:** avec la raison en rouge.

**Connecter Patreon** ouvre Patreon dans votre navigateur et la ligne passe en attente, avec **Annuler** à côté. Une fois la liaison faite, le bouton devient **Déconnecter**. Le lien est conservé d'un lancement à l'autre : la question est donc posée une fois, et non à chaque ouverture de l'application.

Si vous êtes mécène d'un palier supérieur, la 0.8.3 le reconnaît : **Déconnecter** puis reconnectez-vous pour actualiser votre palier. C'est le palier qui décide si un événement spécial de soutien est jouable ou seulement un aperçu verrouillé, et se connecter ou se déconnecter le déverrouille ou le reverrouille sur-le-champ, sans redémarrer l'app. Une session expirée vous fait retomber sur **Gratuit** toute seule, et l'événement se reverrouille avec elle. Voir [Les événements spéciaux](FR-Special-Events).

## Ce qui n'est pas dans Settings

- **La langue de l'interface.** C'est le bouton drapeau de la barre supérieure, avec treize langues. Voir [Aider dans votre langue](FR-Helping-With-Your-Language).
- **Le panneau du casque** — son affichage, sa taille, sa distance et la touche qui clique. Ces réglages se trouvent à côté du bouton **Jouer**, parce que c'est le moment où ils prennent effet.
- **La longueur de course.** Elle se choisit course par course, sur l'écran de préparation.
- **Les aides, les dégâts et les pénalités.** Le mod ne les écrit jamais, dans aucun mode de difficulté. Elles restent là où vous les avez réglées dans les options d'AMS2.
- **Low RAM** et **Restaurer les originaux**, le bouton qui vous rend vos propres fichiers de pilotes IA. Les deux sont sur l'écran de lancement.

## Si quelque chose semble anormal

- **« Je gagne tout sans piloter et les résultats ont l'air faux »** - **Simulation de course (debug)** est activé. Cherchez la pastille ambre **SIM** dans la barre supérieure, à côté de vos crédits ; l'interrupteur est dans **Réglages** → **Préférences de l'app**, et il en existe une copie sur l'écran de lancement. Désactivez-le et la course suivante se lancera pour de vrai dans le jeu. Les résultats inventés déjà présents dans la sauvegarde y restent.
- **« Chaque course est un podium et je ne touche jamais au volant »** - même interrupteur. L'écran d'attente affiche **Simulation de la course…** au lieu de vous demander de piloter ; c'est le signe avant même que le résultat n'arrive.
- **« Je ne trouve pas du tout Settings »** - les onglets n'apparaissent qu'une fois l'application reliée à AMS2. Avant cela, il n'y a que l'écran de lancement.
- **« Share race data et Content & DLC ne sont pas à l'écran »** - le mod chargé dans le jeu est plus ancien que l'application. Fermez AMS2 et relancez-le depuis **Jouer**.
- **« Ma manette affiche No controller alors qu'elle fonctionne dans le jeu »** - pressez un bouton dessus avec la fenêtre de l'application au premier plan. Rien n'apparaît dans **Périphériques détectés** avant cela.
- **« Les huit lignes de boutons ne sont pas là »** - **Contrôle à la manette** doit être sur **Activé** et un périphérique doit être sélectionné dans **Périphériques détectés** : ces lignes appartiennent au périphérique sélectionné.
- **« J'ai réassigné les boutons et mon autre volant a perdu ses réglages »** - non. Les affectations sont propres à chaque périphérique, et **Réinitialiser par défaut** ne touche que celui qui est sélectionné dans la liste.
- **« J'ai réglé Most cars on track et la grille fait la même taille »** - le réglage s'applique au lancement suivant. Si AMS2 était déjà ouvert quand vous l'avez changé, fermez et rouvrez le jeu.
- **« Un DLC que je possède affiche Not detected »** - regardez s'il est sur **Auto**, **Oui** ou **Non**. En **Auto**, la ligne sous le pack vous dit ce que la détection a conclu ; passez-le sur **Oui** pour passer outre, et ce choix survit aux mises à jour du jeu.
- **« Le bouton On d'un pack ne fait rien »** - la ligne indique **Pas sur ton compte Steam**. Le mod n'activera pas du contenu que le compte ne possède pas ; **Non** et **Auto** fonctionnent toujours.
- **« Je veux changer le Rythme de carrière »** - faites-le ici. Il s'applique à partir de votre prochain résultat.
- **« J'ai changé de profil et les rivaux en piste sont les mauvais »** - relancez AMS2. La bannière ambre **Redémarrer AMS2** dans **Profils** dit exactement cela : le jeu a lu les grilles à son démarrage.
- **« J'ai supprimé une carrière par accident »** - deux pressions sont nécessaires et il n'y a pas d'annulation. Seule une copie du dossier faite par vos soins la ramène.
- **« La régénération des images échoue tout de suite »** - lisez le message. Un Runtime .NET 64 bits manquant et un outil d'extraction endommagé se signalent tous les deux et disent quoi faire ; tout le reste part dans le journal.
## Voir aussi

- [Difficulté et IA adaptative](FR-Difficulty-And-Adaptive-AI)
- [Météo et format de course](FR-Weather-And-Race-Format)
- [Où vit votre sauvegarde](FR-Where-Your-Save-Lives)
- [Les DLC et le contenu manquant](FR-DLC-And-Missing-Content)
- [Rivaux et grilles](FR-Rivals-And-Grids)
- [Naviguer sans souris](FR-Navigating-Without-A-Mouse)
- [Jouer en VR](FR-Playing-In-VR)
- [Les événements spéciaux](FR-Special-Events)
- [Mise à jour et désinstallation](FR-Updating-And-Uninstalling)
- [Signaler un bug](FR-Reporting-A-Bug)
- [Glossaire](FR-Glossary)
- [Dépannage](FR-Troubleshooting)

---

[English](Settings) · [Español](ES-Settings) · [Português](PT-Settings) · [Italiano](IT-Settings) · [Deutsch](DE-Settings) · **Français** · [Русский](RU-Settings) · [한국어](KO-Settings)

_Zero to Apex 0.8.3 - page reviewed 2026-12-22._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
