# Limites connues

Ce que Zero to Apex ne sait pas faire, et ce qu'il fait d'une manière qu'il vaut mieux apprendre maintenant que découvrir au milieu d'une saison.

## Problèmes connus de la 0.8.3

- **Les voitures achetées avant la 0.8.3** peuvent encore être revendues à l'ancienne, de même qu'une voiture achetée avec 100 % de remise.
- **Les tryouts** peuvent encore modifier votre rating, votre XP et votre REP. Il n'est pas confirmé qu'un tryout ne compte jamais dans un championnat.
- **Résultats non enregistrés.** Certains joueurs signalent des courses qui ne sont pas prises en compte. L'app vous avertit quand AMS2 a un bloc Shared Memory qui n'est jamais rempli ; d'autres causes restent ouvertes. Envoyez votre journal si cela vous arrive.
- **Invitations qui n'arrivent pas.** Certains joueurs de haut niveau n'en signalent aucune. Aucune règle n'a changé dans cette version.
- **Le rythme de l'IA en qualifications** peut sembler bien plus rapide qu'en course.
- **Plantage au lancement** signalé par un joueur. Pas encore de correctif.
- **S'inscrire à une manche future** peut afficher deux dates différentes dans l'avertissement, la date d'arrivée et la date de la course.
- **Quelques pilotes F-Classic** (Erik Comas, Mauricio Gugelmin) manquent encore à la liste des pilotes.
- **Les nouvelles photos de voitures** n'apparaissent pas tant que vous n'avez pas régénéré les assets du jeu (**Réglages** → **Assets du jeu** → **Régénérer**).
- **La VR via Virtual Desktop et SteamVR peut saccader**, avec ou sans le mod.

## C'est à l'application de démarrer le jeu. Il n'y a pas de contournement.

Le mod entre dans Automobilista 2 par un fichier que l'application dépose dans votre dossier de jeu avant le lancement, et Windows lit ce fichier une fois, au démarrage. Le fichier n'est là que tant que l'application est ouverte, et il est retiré quand vous la fermez.

Donc un AMS2 démarré depuis Steam, depuis un raccourci du bureau ou depuis le dossier du jeu est un AMS2 ordinaire. Pas de carrière, pas de grilles à vous, aucun résultat enregistré, aucun moyen de se raccrocher après coup. Passez toujours par **Jouer**.

La VR n'y change rien. **Mode de lancement du jeu** avec **VR** sélectionné, et la ligne **Runtime VR** en dessous — **SteamVR**, **Oculus VR**, **Choisir dans Steam** — ne décident que de la *façon* dont l'application démarre le jeu. Elles ne vous donnent aucun moyen de le démarrer vous-même et d'être raccroché. Si AMS2 est déjà ouvert quand vous appuyez sur **Jouer**, le bouton devient **Redémarrer AMS2** et s'explique avant de fermer quoi que ce soit : **AMS2 est déjà ouvert. Windows ne lit le fichier de l'overlay qu'au démarrage du jeu, donc il faut le redémarrer. Toute course en cours sera perdue.**

Il n'existe aucun réglage pour désactiver cela, et il n'y en aura pas.

## AMS2 lit ce que nous écrivons une fois, au lancement

Le jeu charge livrées et réglages à son démarrage, si bien que la plupart des changements faits pendant qu'AMS2 tourne arrivent en piste au lancement suivant. Les grilles de pilotes sont l'exception : l'app les recharge sans redémarrage.

| Ce qui a changé | Où vous le voyez | Ce qu'il faut |
|---|---|---|
| Des pilotes ont changé de volant après une signature ou un passage de saison | Rien : l'app recharge les grilles dans le jeu en cours. Uniquement en cas d'échec, une fenêtre, **Les grilles en piste sont dépassées** | **Redémarrer AMS2** dans cette fenêtre, ou **Ignorer** pour continuer à courir avec les anciennes compositions. |
| Vous avez installé une livrée | **Installed — restart AMS2 to see it** | Un redémarrage |
| Vous avez changé **Max. de voitures en piste** | **Nouvelle limite enregistrée. AMS2 la lit au démarrage — si le jeu est déjà ouvert, redémarre-le pour courir avec cette limite.** | Un redémarrage |
| Vous avez changé de profil de carrière et les grilles ont été reconstruites | **Les grilles ont été régénérées pour ce profil. Redémarre AMS2 pour les appliquer.** | Un redémarrage |
| Un nouvel événement spécial a été publié | Il apparaît sous **Événements spéciaux** quand vous rouvrez l'application | Redémarrer le jeu ; l'invitation atteint votre **Messages** (l'onglet des courriers) au démarrage suivant |

Les événements spéciaux sont cherchés à chaque ouverture de l'application, pas sur une minuterie : c'est donc rouvrir l'application qui les récupère. Sans connexion, ceux que vous aviez déjà sont conservés et rien n'est perdu.

## Fenêtre sans bordure uniquement

AMS2 doit tourner en fenêtre sans bordure, ce que vérifie l'assistant de premier démarrage, et il n'y a ni mode plein écran ni réglage pour lever l'exigence. Si le plein écran donne plus d'images par seconde que la fenêtre sans bordure sur votre machine, cet écart est le prix à payer pour faire tourner le mod : l'application recouvre la fenêtre du jeu en mode gestion et rend le focus quand vous appuyez sur Race, et ni l'un ni l'autre ne fonctionne contre une fenêtre que le jeu possède en exclusivité.

Ce que vous obtenez en échange, c'est que l'application ne dessine pas par-dessus votre course. Dès le lancement d'une course elle est réduite, et elle ne revient devant qu'une fois que vous êtes de retour au menu principal d'AMS2. **Réglages** → **Changement de focus auto** désactive ce passage de main si vous préférez déplacer les fenêtres vous-même. [Réglages AMS2 obligatoires](FR-Required-AMS2-Settings) donne tout le raisonnement et l'étape de l'assistant.

## Ce que le mod vous coûte pendant que vous roulez

Le mod tourne à l'intérieur d'Automobilista 2, sur le fil d'exécution même qui dessine vos images : il n'est donc pas gratuit. Deux choses dans l'application changent ce coût, et les deux valent la peine d'être essayées avant tout le reste :

- **Réglages** → **Performance** → **Max. de voitures en piste** rogne les grandes grilles au nombre que vous choisissez. **Sans limite** les laisse telles quelles. Cela s'applique au lancement suivant du jeu.
- **RAM faible (expérimental)**, en bas à gauche de l'écran **Jouer** : *Turn ON if AMS2 freezes for a long time (and its RAM shoots up) when you hit Race. It stops the mod from doing a heavy full-memory scan while the race loads.* Celui-là vise un gel long au lancement, pas un à-coup pendant que vous roulez.

Un à-coup répété n'est pas quelque chose que vous ayez à deviner. Quand une image met bien plus de temps qu'elle ne le devrait, le mod l'inscrit dans le journal avec le détail de la partie de son propre travail qui a mangé le temps. **Réglages** → **Support** → **Voir le journal** ouvre le dossier. Mettez cela dans votre signalement et la cause vient avec.

En VR, il y a un cas de plus. Le panneau du casque est censé se déployer dans les menus et se rétracter quand vous roulez. S'il est convaincu que vous êtes encore dans les menus, il continue de recopier la fenêtre pendant toute la course, ce qui se ressent comme une saccade régulière. La raison habituelle est **Shared Memory** désactivé dans AMS2, qui laisse le mod incapable de distinguer une course d'un menu — [Réglages AMS2 obligatoires](FR-Required-AMS2-Settings) traite ce réglage.

## Les cockpits dynamiques ont besoin du sélecteur de lancement de Steam

Les outils de compensation pour cockpit dynamique ont besoin d'AMS2 démarré dans son mode OpenXR, et Steam ne propose ce mode que par son propre sélecteur de lancement. Les lancements VR directs de l'application — **SteamVR** et **Oculus VR** — passent à côté du sélecteur et ne l'atteignent donc jamais.

La voie de passage est **Choisir dans Steam**, que **Mode de lancement du jeu** décrit exactement ainsi : *'Choose in Steam' opens Steam's own launch picker — use it to pick AMS2's OpenXR mode (needed by motion-rig compensation tools).* La ligne **Runtime VR** l'intitule **Opens Steam's launch picker — OpenXR, motion rigs, OpenComposite**.

Cela vous coûte deux choses. Le panneau flottant dans le casque n'est pas armé sur cette voie, parce que l'application ne peut pas savoir quelle option vous avez choisie dans le sélecteur : vous gérez donc votre carrière sur l'écran. Et l'application ne peut pas répondre au sélecteur à votre place : si vous le laissez en plan, le lancement dépasse le délai et vous obtenez **AMS2 n'a pas démarré à temps.** pendant que Steam attend un clic.

## Le clavier du casque n'a pas de lettres accentuées

Le **Clavier à l'écran** (clavier à l'écran) avec lequel vous tapez les noms de pilote et d'équipe dans le casque porte l'alphabet latin de base, les chiffres, le trait d'union, le point et l'apostrophe, plus **espace**, **effacer** et **terminé**. Ni Ñ ni accents, délibérément : chaque rangée en plus est une rangée de touches de plus à rater du regard.

Si votre nom demande un caractère qui n'y est pas, tapez-le sur le bureau, avant de mettre le casque ou avec le jeu fermé.

## Les pénalités ne sont pas lues

Le mod regarde votre course par le canal de mémoire partagée d'AMS2, et ce canal transporte une courte liste : où vous roulez, les tours accomplis, si vous avez eu un accrochage, si un tour a été invalidé, si vous êtes sous drapeau noir, et combien de dégâts aérodynamiques la voiture porte. C'est de cette liste qu'est construit le verdict **Course propre**.

Les pénalités n'y sont pas. Une pénalité pour excès de vitesse dans la voie des stands, un passage par les stands, un stop-and-go — le mod n'en voit aucune. Aucune ne gâche votre course propre, et aucune n'apparaît nulle part dans **Résultats**.

Elles vous coûtent quand même quelque chose, mais uniquement par la place à laquelle vous terminez, et uniquement si le jeu a fini de les appliquer avant que le mod ne regarde. Le classement que le mod enregistre est celui en direct au moment où la course se termine. Une pénalité en temps que le jeu ajoute ensuite à votre temps de course, changeant l'ordre sur son propre écran de résultats, arrive trop tard pour être vue. L'écran d'avant-course fait la même remarque sur le fait de partir plus tôt : *For a clean result, wait until everyone crosses the line.*

## Les tableaux sont classés sous le nom que rapporte le jeu

Les classements de championnat s'accumulent sous le nom qu'Automobilista 2 donne au mod pour vous — votre nom Steam ou AMS2 — et non sous celui de votre fiche de pilote. La fiche décide de ce que vous lisez à l'écran ; le jeu décide de la case sous laquelle les tableaux vous rangent.

Quand ces deux-là cessent de correspondre, le mod le corrige pour vous. Renommez-vous sur la fiche et les tableaux se déplacent sur-le-champ ; changez votre nom Steam et ils se déplacent la première fois que le mod voit le nouveau, avant tout arbitrage. Dans les deux cas, il fusionne vos lignes dans chaque tableau de championnat de cette carrière, pour que vous restiez un seul pilote au lieu d'en devenir deux. Le journal l'enregistre : *driver renamed … championship table(s) moved with you.*

Deux bords méritent d'être connus. La fusion est bien une fusion : là où l'ancien nom et le nouveau détiennent tous deux un résultat pour la même manche, le meilleur survit et l'autre disparaît, et il n'y a pas de retour en arrière. Et ce qui se déplace, ce sont les tableaux de championnat — points et positions. Rien d'autre n'est réécrit pour correspondre.

## Deux courses auxquelles vous ne pouvez pas assister toutes les deux

Une manche n'occupe pas seulement son jour de course. Elle retient un bloc de jours autour, et la largeur de ce bloc dépend de la série : une manche de club ou de karting retient le jour où elle se court et rien d'autre, une manche régionale, GT ou stock retient aussi la veille, une manche de monoplace de haut niveau retient tout le week-end de course, et une manche qui dure une journée entière ou plus retient presque toute la semaine. Deux manches se télescopent quand ces blocs se touchent : une manche du samedi sur un circuit peut donc se télescoper avec une manche du dimanche sur un autre.

Même jour et même circuit font exception. Ces deux-là ne se télescopent que si leurs horaires de déroulement se chevauchent réellement, ce qui permet à un vrai doublé de tenir. Et une course de souvenir ne se télescope jamais avec rien : c'est du temps libre.

Vous êtes prévenu avant que cela ne vous coûte quoi que ce soit. **Course** met un **⚠** sur un jour en conflit et l'en-tête les compte, **{n} enrolled · {n} clashes**. En lancer une déclenche **Conflit de calendrier** — *You already have {series} that day. Racing this will mark that race as a DNF. Continue?* — avec **Courir quand même** comme bouton que vous devez presser vous-même. **Championnats** marque la manche à laquelle vous avez renoncé comme **Conflit**, et toute autre course ce jour-là sur un autre circuit passe à **Ailleurs** une fois que vous avez couru, parce que la journée est dépensée.

Ce DNF n'est pas une ligne vide. Dans une série où vous êtes sous contrat, il compte comme une manche à laquelle vous ne vous êtes pas présenté : votre Rating encaisse la pénalité d'absence, le manquement s'inscrit au dossier de votre contrat, et assez de manquements déchirent le contrat avant la fin de la saison.

## Avertissements de conflit

Avant que vous signiez, l'app avertit des conflits avec ce que vous avez déjà signé et avec les offres encore ouvertes, manche par manche, y compris le calendrier de la saison suivante pendant une fenêtre de transferts. Elle avertit et ne vous bloque pas.

## Vos propres fichiers Custom AI

Le mod écrit ses grilles dans le dossier des pilotes IA du jeu lui-même tant que l'app est ouverte, et rend le dossier quand vous la fermez. Pour chaque catégorie qu'il écrit, votre fichier est d'abord mis de côté avec une sauvegarde à côté ; fermer l'app supprime les fichiers du mod et remet les vôtres, si bien qu'AMS2 lancé seul court avec vos fichiers. Les grilles sont réécrites à la prochaine ouverture de l'app. **Restaurer les originaux**, en bas à gauche de l'écran **Jouer**, fait la même chose à la main, à tout moment : *Le mod de carrière écrit ses propres grilles d'IA dans UserData\CustomAIDrivers, en sauvegardant tout fichier que tu avais déjà… Ferme d'abord AMS2 ; le mod réécrira ses grilles la prochaine fois que tu joueras.* Fermez le jeu, sinon le bouton refuse — **Ferme Automobilista 2 d'abord — ses fichiers sont utilisés tant que le jeu tourne.** — et quand il s'exécute, il dit ce qu'il a fait : **Terminé — {n} de tes fichiers restaurés, {n} fichiers du mod supprimés.**

Les classes que le mod ne court jamais ne sont jamais touchées. Pour une classe qu'il court, en revanche, votre fichier n'est pas celui qui tourne tant que la grille du mod est en place : les deux ne peuvent pas être le plateau en même temps. Restaurer vous le rend, et le mod réécrit le sien la prochaine fois que vous jouez : c'est donc un échange, pas une fusion.

Si la mise de côté de votre fichier échoue — fichier verrouillé par quelque chose, problème de permissions, disque plein — le mod n'écrit rien pour cette classe plutôt que de risquer votre fichier. Vous courez cette manche contre les pilotes du jeu au lieu des nôtres.

Une catégorie de manches fait tourner des pilotes génériques pour une autre raison. Les circuits à faible appui comme Monza et Le Mans, ainsi que les ovales, mettent les voitures dans un autre kit de carrosserie, et AMS2 cherche alors la grille sous un autre nom de classe. Toutes les variantes que nous connaissons sont couvertes ; s'il en manque une, le mod le dit en piste et nomme la classe dans le journal pour qu'elle puisse être ajoutée. [Rivaux et grilles](FR-Rivals-And-Grids) détaille cette vérification.

## Solo uniquement

Tout ce que fait le mod est en solo. Il écrit votre course dans le **Custom Race** d'Automobilista 2, la surveille, et en relit le résultat. Il n'y a ni coopératif, ni carrière partagée, ni salon en ligne, et rien dans la conception ne penche dans cette direction.

Passer en ligne après une session de carrière est une rupture nette plutôt qu'un changement de mode, et le jeu le dit sur l'écran d'avant-course : *Racing online next? Close the app and restart the game first.* Cela retire le fichier du mod de votre dossier de jeu, ce qu'une session en ligne mérite.

## Si quelque chose cloche

- **« J'ai lancé AMS2 moi-même et l'application ne s'est jamais raccrochée »** — le jeu ne lit le fichier du mod qu'au démarrage, et ce fichier n'est dans votre dossier que tant que l'application est ouverte. Appuyez sur **Jouer** et laissez l'application faire.
- **« Je veux lancer en VR sans ouvrir l'application d'abord »** — impossible. Le lien se fait avant le démarrage du jeu, à plat comme en VR.
- **« La fenêtre sans bordure me coûte des images et je veux le plein écran »** — il n'y a pas de mode plein écran. Essayez plutôt **Réglages** → **Performance** → **Max. de voitures en piste**.
- **« Le jeu a des à-coups toutes les quelques secondes quand l'application est accrochée »** — **Voir le journal** dans **Réglages** → **Support** nomme la partie du mod qui prend trop de temps sur ces images. En VR, vérifiez que Shared Memory est bien activé : sans lui, le panneau du casque continue de recopier pendant toute la course au lieu de se rétracter.
- **« AMS2 gèle une minute quand j'appuie sur Race »** — **RAM faible (expérimental)**, en bas à gauche de l'écran **Jouer**. Cela s'applique au lancement suivant du jeu.
- **« Ma compensation de mouvement s'arrête quand c'est l'application qui lance le jeu »** — elle a besoin du mode OpenXR d'AMS2, que seul le sélecteur de Steam propose. Réglez le runtime sur **Choisir dans Steam**, et attendez-vous à ce que le panneau du casque reste éteint sur cette voie.
- **« J'ai pris une pénalité dans la voie des stands et l'application a fait comme si de rien n'était »** — elle ne lit pas les pénalités. Votre course propre est jugée sur les contacts, les tours invalidés, les drapeaux noirs et les dégâts ; la pénalité n'atteint le mod que par la position à laquelle vous terminez.
- **« J'ai terminé devant quelqu'un et l'application nous met dans l'autre sens »** — le mod enregistre le classement en direct à la fin de la course : une pénalité en temps ajoutée après le drapeau n'y est donc pas.
- **« J'ai changé de nom et le classement me compte deux fois »** — renommer la fiche fusionne sur-le-champ ; un changement de nom Steam fusionne à la prochaine fois que le mod le voit. Si les deux noms ont marqué dans la même manche, seul le meilleur résultat survit à la fusion.
- **« J'ai couru et une autre série est passée en DNF »** — leurs jours occupés se chevauchaient. La boîte **Conflit de calendrier** le dit avant que vous ne lanciez, et **Courir quand même** est le bouton qui l'accepte.
- **« Les deux courses étaient des jours différents et l'une est quand même passée en DNF »** — un gros week-end retient les jours autour, pas seulement le sien. Les marques ⚠ dans **Course** montrent les jours qu'une manche prend réellement.
- **« L'autre course du jour affiche maintenant Elsewhere »** — vous avez déjà couru ailleurs ce jour-là. Une course par jour, sauf s'il s'agit du même circuit à un horaire qui ne se chevauche pas.
- **« L'app va-t-elle supprimer mes propres fichiers de pilotes IA ? »** - non. Ils sont sauvegardés par catégorie et **Restaurer les originaux** sur l'écran **Jouer** vous les rend.
- **« J'ai restauré mes fichiers et les grilles du mod sont revenues »** — elles sont réécrites la prochaine fois que vous jouez. Restaurer n'est pas un interrupteur d'arrêt.
- **« Y a-t-il du coopératif ou du multijoueur ? »** — non, et rien n'est prévu.
## Voir aussi

- [Se raccrocher à AMS2](FR-Linking-With-AMS2)
- [Réglages AMS2 obligatoires](FR-Required-AMS2-Settings)
- [Configuration requise et compatibilité](FR-Requirements-And-Compatibility)
- [Jouer en VR](FR-Playing-In-VR)
- [Dépannage de la VR](FR-VR-Troubleshooting)
- [Rivaux et grilles](FR-Rivals-And-Grids)
- [L'horloge et le calendrier](FR-The-Clock-And-The-Calendar)
- [Les événements spéciaux](FR-Special-Events)
- [Glossaire](FR-Glossary)
- [Dépannage](FR-Troubleshooting)
- [Signaler un bug](FR-Reporting-A-Bug)

---

[English](Known-Limitations) · [Español](ES-Known-Limitations) · [Português](PT-Known-Limitations) · [Italiano](IT-Known-Limitations) · [Deutsch](DE-Known-Limitations) · **Français** · [Русский](RU-Known-Limitations) · [한국어](KO-Known-Limitations)

_Zero to Apex 0.8.3 - page reviewed 2026-12-22._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
