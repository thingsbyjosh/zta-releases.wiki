# Mise à jour et désinstallation

Comment l'application se met à jour, ce qu'elle écrit dans votre dossier Automobilista 2, et comment récupérer chacun de ces fichiers.

## Mettre à jour vers la 0.8.3

Sauvegardez d'abord `%LocalAppData%\ZeroToApex\saves`. Cette version ne fonctionne qu'avec AMS2 V1.7.0 ; si vous restez sur la branche `previousbuild` dans Steam, gardez la 0.8.2. Après l'installation, allez dans **Réglages** → **Assets du jeu** → **Régénérer**, et n'ouvrez plus une carrière mise à jour avec la 0.8.2. [Versions et mises à jour](FR-Versions-And-Updates) détaille les étapes.

## Mettre l'application à jour

L'application cherche une nouvelle version à chaque ouverture. S'il y en a une, un panneau intitulé **Mise à jour disponible** apparaît avec le numéro de version, une liste **Quoi de neuf** et deux boutons.

**Quoi de neuf** donne un titre par changement, avec le nombre de changements indiqué à côté. **Voir le détail** déplie le paragraphe sous chaque titre et **Titres seulement** les replie. Quand les notes d'une version ne sont pas écrites sous cette forme, le bloc n'est simplement pas dessiné, et le reste du panneau fonctionne normalement.

**Plus tard** met le panneau de côté jusqu'à la prochaine ouverture de l'application. Il n'apparaît jamais par-dessus une course déjà lancée.

Vous pouvez aussi aller le chercher. **Réglages** → **Mises à jour** affiche **Current version** et un bouton **Chercher des mises à jour**, et répond soit **Tu es à jour**, soit avec la version disponible, suivie du même bloc **Quoi de neuf** et d'un bouton **Installer maintenant**. L'écran qui porte le bouton **Jouer** affiche la version installée en bas à gauche, avec cette même ligne d'état à côté.

**Installer maintenant** télécharge la version, affiche **Téléchargement…** avec un pourcentage, puis annonce **Redémarrage pour mettre à jour…** et redémarre l'application pour vous. Si quelque chose échoue, la ligne indique **Update error** avec la raison et rien n'est installé. Le panneau de démarrage ne vous laisse plus alors que **Plus tard** ; **Réglages** → **Mises à jour** remet son bouton sur **Chercher des mises à jour**, et c'est de là que vous réessayez. L'application ne prend ses mises à jour que depuis les versions officielles, ce que dit la ligne sous ce titre.

Fermez Automobilista 2 avant d'en installer une. La mise à jour ne ferme pas le jeu pour vous et ne touche pas à vos fichiers d'IA, mais l'application redémarre pour terminer, et un jeu déjà en cours conserve la version avec laquelle il a démarré. L'application le formule à sa manière quand vous essayez de vous raccrocher à un jeu déjà ouvert : *Windows only reads the overlay file when the game starts, so it has to be restarted.*

## Ce qu'une mise à jour fait à votre carrière

Carrières, profils, réglages et journaux vivent dans `%LOCALAPPDATA%\ZeroToApex`, et installer une version ne touche pas à ce dossier. Une carrière ouverte dans une version plus récente est mise à jour, et revenir à une plus ancienne n'est pas pris en charge. Une sauvegarde écrite par un build plus ancien s'ouvre après la mise à jour avec sa difficulté par catégorie, son mode météo, son réglage des drapeaux jaunes, son choix de télémétrie et ses contrats tels qu'ils étaient. Si votre carrière vient d'un build qui gardait ses fichiers sous l'ancien nom de dossier, l'app la trouve toujours. Une carrière laissée libre hors du dossier des sauvegardes y est rangée au démarrage suivant, saison et classements compris, et elle n'écrase jamais une plus récente qui s'y trouve.

Ce qu'une mise à jour change, en revanche, ce sont les données propres au mod : calendriers, séries et liste des livrées recommandées. L'application contrôle ces données à chaque démarrage et copie la nouvelle version quand elles ont changé : elles arrivent donc au premier démarrage après l'installation, c'est-à-dire au redémarrage que la mise à jour effectue elle-même.

## Après une mise à jour d'Automobilista 2

Deux choses valent la peine d'être faites quand le jeu lui-même se met à jour.

Les nouvelles voitures et les nouveaux circuits ont besoin de leurs images. **Réglages** → **Assets du jeu** → **Régénérer**, qui vous dit ce qu'il va faire : *Régénère après une mise à jour d'AMS2 pour récupérer les nouvelles voitures et pistes. Les images existantes sont conservées ; seules celles qui manquent sont créées.*

Si le mod n'a pas encore rattrapé le jeu, vous obtenez l'écran **Version d'AMS2 non prise en charge**, qui nomme la version que vous avez et celles que cette version du mod prend en charge, et propose **Chercher une mise à jour du mod** et **Continuer quand même (à tes risques)**. Prenez la première avant la seconde.

## Ce que le mod écrit dans votre dossier de jeu

Trois choses, et elles se reprennent de trois manières différentes.

| Quoi | Où | Qui le reprend |
|---|---|---|
| Grilles d'IA des catégories que vous courez | `UserData\CustomAIDrivers` | l'app à sa fermeture, **Restaurer les originaux** et le désinstalleur |
| `dinput8.dll`, le fichier par lequel le jeu charge le mod | à côté de l'exécutable du jeu | l'application quand vous la fermez, et le désinstallateur |
| Les packs de livrées installés depuis **Skins** | `Vehicles\Textures\CustomLiveries\Overrides` | personne |

Avant d'écrire une grille, le mod met de côté votre propre fichier pour cette catégorie et le conserve. Un fichier qu'il n'a jamais écrasé ne lui appartient pas, et reste où il est.

`dinput8.dll` est retiré quand vous fermez l'application, Alt+F4 compris, et nettoyé au démarrage suivant si l'application a été tuée plutôt que fermée. Windows refusant de supprimer un fichier que le jeu garde ouvert, si Automobilista 2 tourne encore, l'application attend qu'il se termine avant de le retirer ; si le jeu survit à cette attente, c'est le démarrage suivant de l'application qui s'en charge. Si vous aviez déjà votre propre `dinput8.dll` à cet endroit, il est mis de côté sous le même nom avec `.ztobak` à la fin, et remis en place quand la copie du mod s'en va.

## Récupérer vos fichiers d'IA d'origine

Le bouton est sur l'écran qui porte **Jouer**, en bas à gauche, sur la même ligne que la version : **Restaurer les originaux**. Il devient **Confirmer restauration** et **Annuler**, deux clics, parce qu'il écrase des fichiers. Le survol du bouton affiche toute la règle : *Le mod de carrière écrit ses propres grilles d'IA dans UserData\CustomAIDrivers, en sauvegardant tout fichier que tu avais déjà. Cela restaure tes originaux et supprime les fichiers du mod. Ferme AMS2 d'abord ; le mod réécrira ses grilles la prochaine fois que tu joues.*

Automobilista 2 doit être fermé. Avec le jeu en cours, vous obtenez **Ferme Automobilista 2 d'abord — ses fichiers sont utilisés tant que le jeu tourne.** et rien n'est touché. Si l'application n'arrive pas à déterminer si le jeu tourne, elle refuse de la même façon et affiche l'erreur rencontrée à la place : fermé est le seul état dans lequel elle agira. Le bouton est aussi grisé pendant que l'application lance le jeu ou est encore en train de se connecter : laissez cet écran se stabiliser d'abord.

Quand cela fonctionne, il répond **Done — {n} of your files restored, {n} mod files removed.** Ce sont deux décomptes différents. « Restaurés » désigne vos propres fichiers remis en place. « Retirés » désigne les grilles du mod dans les catégories où vous n'aviez aucun fichier à vous. Si le premier nombre est plus petit que vous ne l'attendiez, c'est voulu : il ne rend que ce qu'il a pris.

La restauration tient jusqu'au lancement suivant. Appuyer sur **Jouer** réécrit les grilles du mod avant le démarrage du jeu : les rivaux nommés reviennent et vos fichiers repartent de côté. Si vous voulez qu'on laisse ce dossier tranquille pour de bon, désinstallez, ou cessez de lancer le jeu depuis l'application.

Si vous préférez aller voir par vous-même, les sauvegardes sont dans ce même dossier, à côté des fichiers dont elles proviennent : votre original garde son propre nom avec `.careerbak` à la fin. Chercher ce mot dans le dossier fait apparaître tous les fichiers que le mod a mis de côté. En remettre un à la main revient à fermer le jeu, supprimer la version du mod et retirer cette terminaison — le bouton ne fait rien d'autre, pour tous à la fois.

Le bouton ne touche qu'à ce dossier-là, et à rien d'autre. `dinput8.dll` n'en fait pas partie, et s'en va quand vous fermez l'application.

Les deux décomptes vont dans le journal, à **Réglages** → **Support** → **Voir le journal**, ce qui vous permet de vérifier après coup que l'opération a bien eu lieu.

**Aucune configuration trouvée — termine d'abord l'assistant de premier lancement.** signifie que l'application ne sait pas où Automobilista 2 est installé. Terminez l'assistant de bienvenue, qui est ce que l'application ouvre quand elle n'a pas de configuration, puis réessayez.

## Désinstaller

Désinstallez **Zero to Apex** depuis Windows comme vous désinstallez n'importe quoi d'autre.

Sa page de confirmation porte une case à cocher qui lui est propre, **Delete the application data**, et elle est décochée au départ.

- Décochée, `%LOCALAPPDATA%\ZeroToApex` reste où il est avec vos carrières, vos profils, vos réglages et vos journaux. Réinstallez l'application plus tard et elle les reprend directement.
- Cochée, ce dossier est supprimé, carrières comprises. L'application n'en garde aucune copie ailleurs. Au moindre doute, copiez le dossier autre part d'abord.

Il nettoie ensuite le dossier du jeu, et il vous parle pendant qu'il le fait :

1. Si Automobilista 2 est ouvert : *Automobilista 2 is running and must be closed to restore your AI files and remove dinput8.dll from the game folder. Anything you have on track will be lost. Click OK to close it, or Cancel to stop the uninstall.* Cancel arrête la désinstallation sans rien changer.
2. Si la fermeture n'a pas abouti : *Could not confirm Automobilista 2 was closed. If it is still running, the next step may offer a retry.*
3. Il restaure les fichiers d'IA exactement comme le fait le bouton, et retire `dinput8.dll` du dossier du jeu.
4. Si ce fichier est encore verrouillé : *dinput8.dll may still be in use, or the restore step failed to run. Close Automobilista 2 and retry, or cancel and remove it by hand later.* Réessayez une fois le jeu vraiment parti.
5. Si autre chose s'est mal passé : *Cleanup finished with warnings (code N). If Automobilista 2 misbehaves, check for a leftover dinput8.dll in the game folder.* La désinstallation se termine quand même. Le numéro vaut la peine d'être cité dans un signalement de bogue.

Vos données sont supprimées en dernier, après ce nettoyage. Annulez à l'une des deux premières invites et la désinstallation s'arrête là, sans rien changer et sans toucher à vos carrières. Annulez à l'invite du fichier verrouillé et la désinstallation va au contraire jusqu'au bout : le fichier reste dans le dossier du jeu pour que vous le supprimiez à la main, et un **Delete the application data** coché emporte quand même vos données.

## Ce que la désinstallation laisse derrière elle

Vos livrées. L'onglet **Skins** installe les packs dans Automobilista 2 lui-même, un dossier par voiture sous `Vehicles\Textures\CustomLiveries\Overrides`, et c'est du contenu de jeu plutôt que du contenu de mod : le jeu lit ces livrées que ce mod soit installé ou non, les packs récupérés ailleurs habitent au même endroit, et vider le dossier emporterait le travail d'autres personnes. Le désinstallateur ne l'ouvre donc jamais. Pour vous débarrasser d'une livrée, fermez le jeu, supprimez le dossier de voiture dont vous ne voulez plus, et relancez AMS2.

Votre réglage d'affichage. Si vous avez laissé l'assistant de bienvenue passer le jeu en fenêtre sans bordure avec **Corrige-le pour moi**, cette modification est allée dans la configuration d'affichage du jeu, et la désinstallation ne la défait pas. Une copie du fichier tel qu'il était avant la modification se trouve juste à côté. Réglez le mode de fenêtre que vous voulez dans les options vidéo du jeu.

Vos propres fichiers d'IA, ce qui est tout l'objet de l'étape de restauration. Après une désinstallation, ce dossier ne contient que ce que vous y avez mis, et rien d'autre.

## Repartir de zéro

Il arrive que la seule réponse à un défaut qui survit à tout le reste soit de remettre le mod dans
l'état du premier jour. L'ordre compte, et il y a un piège dedans.

1. **Copiez d'abord vos carrières.** `%LOCALAPPDATA%\ZeroToApex\saves\profiles` est le dossier qui
   les contient. Copiez-le ailleurs — le bureau fera l'affaire. Rien de ce qui suit dans cette liste
   ne demande confirmation avant de supprimer.
2. **Désinstallez depuis Windows**, et non en supprimant des dossiers. C'est le désinstallateur qui
   restaure vos propres fichiers d'IA et qui retire `dinput8.dll` du dossier du jeu ; supprimer à la
   main saute les deux. Répondez à ses invites : la section ci-dessus les passe une par une.
3. **Supprimez ensuite les deux dossiers restants.** Voilà le piège : il y en a deux, au même
   endroit, et leurs noms ne diffèrent que par les espaces.

   | Dossier | Ce qu'il contient |
   |---|---|
   | `%LOCALAPPDATA%\Zero to Apex` | L'application elle-même, là où l'installateur l'a mise |
   | `%LOCALAPPDATA%\ZeroToApex` | Vos carrières, vos réglages, vos journaux et les données téléchargées |

   Supprimez aussi, si vous en trouvez un, le dossier qui traîne depuis avant le changement de nom :
   `%LOCALAPPDATA%\AMS2Career`. Les carrières en ont été sorties automatiquement, si bien qu'il ne
   contient plus rien dont vous ayez besoin.
4. **Réinstallez**, et indiquez votre jeu à l'assistant de bienvenue comme la première fois.
5. **Récupérez vos carrières** avec **Importer un save existant**, l'import de sauvegarde de l'assistant,
   ou en remettant à sa place le dossier copié à l'étape 1.

Deux choses qu'une réinstallation propre ne touche pas, parce qu'aucune des deux n'appartient au
mod : les livrées que vous avez installées dans Automobilista 2, et le réglage d'affichage sans
bordure si vous avez laissé l'assistant le modifier. Les deux sont traitées plus haut, dans ce que
la désinstallation laisse derrière elle.

## Si quelque chose cloche

- **« J'ai désinstallé et les skins du mod sont toujours dans le jeu »** — ce sont des livrées que vous avez installées dans Automobilista 2, pas des fichiers du mod, et le désinstallateur laisse le dossier de livrées du jeu tranquille exprès. Fermez le jeu et supprimez les dossiers de voitures dont vous ne voulez plus sous `Vehicles\Textures\CustomLiveries\Overrides`.
- **« Restore originals me dit de fermer AMS2 alors que le jeu est fermé »** — un processus resté en arrière-plan compte quand même. Cherchez AMS2AVX.exe dans le Gestionnaire des tâches et réessayez. Si le message est une erreur inhabituelle plutôt que cette ligne, c'est la vérification elle-même qui a échoué et rien n'a été touché, ce qui est délibéré.
- **« J'ai restauré mes fichiers et les pilotes du mod sont revenus sur la grille »** — **Jouer** réécrit les grilles avant chaque lancement. La restauration dure jusque-là.
- **« La restauration a remis moins de fichiers qu'il n'y en a dans le dossier »** — elle ne rend que les fichiers qu'elle a mis de côté. Les autres n'ont jamais été écrasés.
- **« J'ai désinstallé et le jeu se comporte encore comme si le mod était là »** — un `dinput8.dll` resté dans le dossier du jeu, ce que pointe précisément l'avertissement de nettoyage. Supprimez-le, jeu fermé. Si vous aviez le vôtre, sa copie est à côté avec `.ztobak` à la fin ; retirez cette terminaison pour le remettre en place.
- **« J'ai mis à jour et un calendrier ou une série ressemble encore à l'ancien »** — les nouvelles données arrivent au premier démarrage de l'application après la mise à jour. Fermez complètement l'application, rouvrez-la, puis relancez AMS2 pour qu'il relise les grilles.
- **« Le panneau de mise à jour revient sans cesse »** — **Plus tard** ne le masque que pour cette session, pas définitivement.
- **« J'ai coché Delete the application data et je veux récupérer ma carrière »** — rien n'en a gardé de copie. Si vous avez un `career.sav` d'avant, **Importer un save existant** de l'assistant de bienvenue le récupère.

## Voir aussi

- [Installation](FR-Installing)
- [Où vit votre sauvegarde](FR-Where-Your-Save-Lives)
- [Configuration requise et compatibilité](FR-Requirements-And-Compatibility)
- [Les livrées et les packs de skins](FR-Skins-And-Liveries)
- [Rivaux et grilles](FR-Rivals-And-Grids)
- [Versions et mises à jour](FR-Versions-And-Updates)
- [Dépannage](FR-Troubleshooting)

---

[English](Updating-And-Uninstalling) · [Español](ES-Updating-And-Uninstalling) · [Português](PT-Updating-And-Uninstalling) · [Italiano](IT-Updating-And-Uninstalling) · [Deutsch](DE-Updating-And-Uninstalling) · **Français** · [Русский](RU-Updating-And-Uninstalling) · [한국어](KO-Updating-And-Uninstalling)

_Zero to Apex 0.8.3 - page reviewed 2026-12-22._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
