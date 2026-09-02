# Limites connues

Ce que Zero to Apex ne sait pas faire, et ce qu'il fait d'une manière qu'il vaut mieux apprendre maintenant que découvrir au milieu d'une saison.

## C'est à l'application de démarrer le jeu. Il n'y a pas de contournement.

Le mod entre dans Automobilista 2 par un fichier que l'application dépose dans votre dossier de jeu avant le lancement, et Windows lit ce fichier une fois, au démarrage. Le fichier n'est là que tant que l'application est ouverte, et il est retiré quand vous la fermez.

Donc un AMS2 démarré depuis Steam, depuis un raccourci du bureau ou depuis le dossier du jeu est un AMS2 ordinaire. Pas de carrière, pas de grilles à vous, aucun résultat enregistré, aucun moyen de se raccrocher après coup. Passez toujours par **Play**.

La VR n'y change rien. **Game launch mode** avec **VR** sélectionné, et la ligne **VR runtime** en dessous — **SteamVR**, **Oculus VR**, **Choose in Steam** — ne décident que de la *façon* dont l'application démarre le jeu. Elles ne vous donnent aucun moyen de le démarrer vous-même et d'être raccroché. Si AMS2 est déjà ouvert quand vous appuyez sur **Play**, le bouton devient **Restart AMS2** et s'explique avant de fermer quoi que ce soit : **AMS2 is already open. Windows only reads the overlay file when the game starts, so it has to be restarted. Any race in progress will be lost.**

Il n'existe aucun réglage pour désactiver cela, et il n'y en aura pas.

## AMS2 lit ce que nous écrivons une fois, au lancement

Le jeu charge les grilles, les livrées et les données de carrière à son démarrage et ne regarde plus jamais. Tout ce qui change pendant qu'AMS2 tourne n'atteint la piste qu'au lancement suivant, pas avant. C'est le même redémarrage sous cinq déguisements :

| Ce qui a changé | Où vous le voyez | Ce qu'il faut |
|---|---|---|
| Des pilotes ont changé de baquet après une signature ou un changement de saison | Bandeau **The grids on track are out of date** — *Drivers have changed seats since AMS2 started. The game only reads the grids when it launches, so restart it to race against the new line-ups.* | **Restart AMS2 now**, sur le bandeau |
| Vous avez installé une livrée | **Installed — restart AMS2 to see it** | Un redémarrage |
| Vous avez changé **Most cars on track** | **New limit saved. AMS2 reads it when it starts — if the game is open right now, restart it to race with this limit.** | Un redémarrage |
| Vous avez changé de profil de carrière et les grilles ont été reconstruites | **The grids were regenerated for this profile. Restart AMS2 to apply them.** | Un redémarrage |
| Un nouvel événement spécial a été publié | Il apparaît sous **Special events** quand vous rouvrez l'application | Redémarrer le jeu ; l'invitation atteint votre **Inbox** (l'onglet des courriers) au démarrage suivant |

Les événements spéciaux sont cherchés à chaque ouverture de l'application, pas sur une minuterie : c'est donc rouvrir l'application qui les récupère. Sans connexion, ceux que vous aviez déjà sont conservés et rien n'est perdu.

## Fenêtre sans bordure uniquement

AMS2 doit tourner en fenêtre sans bordure, ce que vérifie l'assistant de premier démarrage, et il n'y a ni mode plein écran ni réglage pour lever l'exigence. Si le plein écran donne plus d'images par seconde que la fenêtre sans bordure sur votre machine, cet écart est le prix à payer pour faire tourner le mod : l'application recouvre la fenêtre du jeu en mode gestion et rend le focus quand vous appuyez sur Race, et ni l'un ni l'autre ne fonctionne contre une fenêtre que le jeu possède en exclusivité.

Ce que vous obtenez en échange, c'est que l'application ne dessine pas par-dessus votre course. Dès le lancement d'une course elle est réduite, et elle ne revient devant qu'une fois que vous êtes de retour au menu principal d'AMS2. **Settings** → **Auto-switch focus** désactive ce passage de main si vous préférez déplacer les fenêtres vous-même. [Réglages AMS2 obligatoires](FR-Required-AMS2-Settings) donne tout le raisonnement et l'étape de l'assistant.

## Ce que le mod vous coûte pendant que vous roulez

Le mod tourne à l'intérieur d'Automobilista 2, sur le fil d'exécution même qui dessine vos images : il n'est donc pas gratuit. Deux choses dans l'application changent ce coût, et les deux valent la peine d'être essayées avant tout le reste :

- **Settings** → **Performance** → **Most cars on track** rogne les grandes grilles au nombre que vous choisissez. **No limit** les laisse telles quelles. Cela s'applique au lancement suivant du jeu.
- **Low RAM (experimental)**, en bas à gauche de l'écran **Play** : *Turn ON if AMS2 freezes for a long time (and its RAM shoots up) when you hit Race. It stops the mod from doing a heavy full-memory scan while the race loads.* Celui-là vise un gel long au lancement, pas un à-coup pendant que vous roulez.

Un à-coup répété n'est pas quelque chose que vous ayez à deviner. Quand une image met bien plus de temps qu'elle ne le devrait, le mod l'inscrit dans le journal avec le détail de la partie de son propre travail qui a mangé le temps. **Settings** → **Support** → **View log** ouvre le dossier. Mettez cela dans votre signalement et la cause vient avec.

En VR, il y a un cas de plus. Le panneau du casque est censé se déployer dans les menus et se rétracter quand vous roulez. S'il est convaincu que vous êtes encore dans les menus, il continue de recopier la fenêtre pendant toute la course, ce qui se ressent comme une saccade régulière. La raison habituelle est **Shared Memory** désactivé dans AMS2, qui laisse le mod incapable de distinguer une course d'un menu — [Réglages AMS2 obligatoires](FR-Required-AMS2-Settings) traite ce réglage.

## Les cockpits dynamiques ont besoin du sélecteur de lancement de Steam

Les outils de compensation pour cockpit dynamique ont besoin d'AMS2 démarré dans son mode OpenXR, et Steam ne propose ce mode que par son propre sélecteur de lancement. Les lancements VR directs de l'application — **SteamVR** et **Oculus VR** — passent à côté du sélecteur et ne l'atteignent donc jamais.

La voie de passage est **Choose in Steam**, que **Game launch mode** décrit exactement ainsi : *'Choose in Steam' opens Steam's own launch picker — use it to pick AMS2's OpenXR mode (needed by motion-rig compensation tools).* La ligne **VR runtime** l'intitule **Opens Steam's launch picker — OpenXR, motion rigs, OpenComposite**.

Cela vous coûte deux choses. Le panneau flottant dans le casque n'est pas armé sur cette voie, parce que l'application ne peut pas savoir quelle option vous avez choisie dans le sélecteur : vous gérez donc votre carrière sur l'écran. Et l'application ne peut pas répondre au sélecteur à votre place : si vous le laissez en plan, le lancement dépasse le délai et vous obtenez **AMS2 didn't start in time.** pendant que Steam attend un clic.

## Le clavier du casque n'a pas de lettres accentuées

Le **On-screen keyboard** (clavier à l'écran) avec lequel vous tapez les noms de pilote et d'équipe dans le casque porte l'alphabet latin de base, les chiffres, le trait d'union, le point et l'apostrophe, plus **space**, **clear** et **done**. Ni Ñ ni accents, délibérément : chaque rangée en plus est une rangée de touches de plus à rater du regard.

Si votre nom demande un caractère qui n'y est pas, tapez-le sur le bureau, avant de mettre le casque ou avec le jeu fermé.

## Les pénalités ne sont pas lues

Le mod regarde votre course par le canal de mémoire partagée d'AMS2, et ce canal transporte une courte liste : où vous roulez, les tours accomplis, si vous avez eu un accrochage, si un tour a été invalidé, si vous êtes sous drapeau noir, et combien de dégâts aérodynamiques la voiture porte. C'est de cette liste qu'est construit le verdict **Clean race**.

Les pénalités n'y sont pas. Une pénalité pour excès de vitesse dans la voie des stands, un passage par les stands, un stop-and-go — le mod n'en voit aucune. Aucune ne gâche votre course propre, et aucune n'apparaît nulle part dans **Results**.

Elles vous coûtent quand même quelque chose, mais uniquement par la place à laquelle vous terminez, et uniquement si le jeu a fini de les appliquer avant que le mod ne regarde. Le classement que le mod enregistre est celui en direct au moment où la course se termine. Une pénalité en temps que le jeu ajoute ensuite à votre temps de course, changeant l'ordre sur son propre écran de résultats, arrive trop tard pour être vue. L'écran d'avant-course fait la même remarque sur le fait de partir plus tôt : *For a clean result, wait until everyone crosses the line.*

## Les tableaux sont classés sous le nom que rapporte le jeu

Les classements de championnat s'accumulent sous le nom qu'Automobilista 2 donne au mod pour vous — votre nom Steam ou AMS2 — et non sous celui de votre fiche de pilote. La fiche décide de ce que vous lisez à l'écran ; le jeu décide de la case sous laquelle les tableaux vous rangent.

Quand ces deux-là cessent de correspondre, le mod le corrige pour vous. Renommez-vous sur la fiche et les tableaux se déplacent sur-le-champ ; changez votre nom Steam et ils se déplacent la première fois que le mod voit le nouveau, avant tout arbitrage. Dans les deux cas, il fusionne vos lignes dans chaque tableau de championnat de cette carrière, pour que vous restiez un seul pilote au lieu d'en devenir deux. Le journal l'enregistre : *driver renamed … championship table(s) moved with you.*

Deux bords méritent d'être connus. La fusion est bien une fusion : là où l'ancien nom et le nouveau détiennent tous deux un résultat pour la même manche, le meilleur survit et l'autre disparaît, et il n'y a pas de retour en arrière. Et ce qui se déplace, ce sont les tableaux de championnat — points et positions. Rien d'autre n'est réécrit pour correspondre.

## Deux courses auxquelles vous ne pouvez pas assister toutes les deux

Une manche n'occupe pas seulement son jour de course. Elle retient un bloc de jours autour, et la largeur de ce bloc dépend de la série : une manche de club ou de karting retient le jour où elle se court et rien d'autre, une manche régionale, GT ou stock retient aussi la veille, une manche de monoplace de haut niveau retient tout le week-end de course, et une manche qui dure une journée entière ou plus retient presque toute la semaine. Deux manches se télescopent quand ces blocs se touchent : une manche du samedi sur un circuit peut donc se télescoper avec une manche du dimanche sur un autre.

Même jour et même circuit font exception. Ces deux-là ne se télescopent que si leurs horaires de déroulement se chevauchent réellement, ce qui permet à un vrai doublé de tenir. Et une course de souvenir ne se télescope jamais avec rien : c'est du temps libre.

Vous êtes prévenu avant que cela ne vous coûte quoi que ce soit. **Race** (l'onglet des courses) met un **⚠** sur un jour en conflit et l'en-tête les compte, **{n} enrolled · {n} clashes**. En lancer une déclenche **Schedule conflict** — *You already have {series} that day. Racing this will mark that race as a DNF. Continue?* — avec **Race anyway** comme bouton que vous devez presser vous-même. **Championships** (l'onglet des championnats) marque la manche à laquelle vous avez renoncé comme **Clash**, et toute autre course ce jour-là sur un autre circuit passe à **Elsewhere** une fois que vous avez couru, parce que la journée est dépensée.

Ce DNF n'est pas une ligne vide. Dans une série où vous êtes sous contrat, il compte comme une manche à laquelle vous ne vous êtes pas présenté : votre Rating encaisse la pénalité d'absence, le manquement s'inscrit au dossier de votre contrat, et assez de manquements déchirent le contrat avant la fin de la saison.

## Les télescopages sont vérifiés contre la saison en cours, et rien d'autre

Sur une offre dans **Market** (l'onglet du marché des pilotes), la pastille **⚠ Calendar conflict** — survolez-la pour **Clashes with: …** — compare cette série aux saisons où vous êtes *déjà inscrit*, avec le calendrier de cette année et uniquement les manches encore à venir.

Les accords signés pendant une fenêtre de transferts démarrent la saison suivante, et un baquet que vous signez dans cette fenêtre n'est pas inscrit avant le changement d'année. Deux offres signées dans la même fenêtre peuvent donc se télescoper toute la saison sans qu'aucune ne porte la pastille. En fin d'année, avec la plupart des manches derrière vous, la vérification a très peu de matière à comparer et la pastille se tait pour la même raison.

La pastille n'est en outre dessinée que sur les offres que vous pourriez signer tout de suite. Une offre réservée à un niveau de carrière ultérieur, une offre que vous avez déjà refusée, et une offre dont vous ne remplissez pas l'exigence de rating n'affichent rien.

Jusqu'au changement d'année, lisez les marques ⚠ de **Race** et **Championships** comme la vraie réponse, et considérez une deuxième signature dans la même fenêtre comme non vérifiée.

## Vos propres fichiers Custom AI

Le mod écrit ses grilles dans le dossier des pilotes IA du jeu, et il n'écrase pas les vôtres. Pour chaque classe qu'il écrit, votre fichier est mis de côté avec une sauvegarde à côté au préalable, et **Settings** → **Game files** → **Restore originals** les remet tous en place et supprime les nôtres : *The career mod writes its own AI grids to UserData\CustomAIDrivers, backing up any file you already had… Close AMS2 first; the mod will rewrite its grids next time you play.* Fermez le jeu, sinon le bouton refuse — **Close Automobilista 2 first — its files are in use while the game runs.** — et quand il s'exécute, il rend compte de ce qu'il a fait : **Done — {n} of your files restored, {n} mod files removed.**

Les classes que le mod ne court jamais ne sont jamais touchées. Pour une classe qu'il court, en revanche, votre fichier n'est pas celui qui tourne tant que la grille du mod est en place : les deux ne peuvent pas être le plateau en même temps. Restaurer vous le rend, et le mod réécrit le sien la prochaine fois que vous jouez : c'est donc un échange, pas une fusion.

Si la mise de côté de votre fichier échoue — fichier verrouillé par quelque chose, problème de permissions, disque plein — le mod n'écrit rien pour cette classe plutôt que de risquer votre fichier. Vous courez cette manche contre les pilotes du jeu au lieu des nôtres.

Une catégorie de manches fait tourner des pilotes génériques pour une autre raison. Les circuits à faible appui comme Monza et Le Mans, ainsi que les ovales, mettent les voitures dans un autre kit de carrosserie, et AMS2 cherche alors la grille sous un autre nom de classe. Toutes les variantes que nous connaissons sont couvertes ; s'il en manque une, le mod le dit en piste et nomme la classe dans le journal pour qu'elle puisse être ajoutée. [Rivaux et grilles](FR-Rivals-And-Grids) détaille cette vérification.

## Solo uniquement

Tout ce que fait le mod est en solo. Il écrit votre course dans le **Custom Race** d'Automobilista 2, la surveille, et en relit le résultat. Il n'y a ni coopératif, ni carrière partagée, ni salon en ligne, et rien dans la conception ne penche dans cette direction.

Passer en ligne après une session de carrière est une rupture nette plutôt qu'un changement de mode, et le jeu le dit sur l'écran d'avant-course : *Racing online next? Close the app and restart the game first.* Cela retire le fichier du mod de votre dossier de jeu, ce qu'une session en ligne mérite.

## Le REP du coin est votre Rating

Le coin supérieur droit de l'application, sous votre nom, affiche **REP** suivi d'un nombre à quatre chiffres. Ce nombre est votre **Rating**, pas vos points de réputation. L'étiquette est au mauvais endroit. Elle sera corrigée.

D'ici là, lisez ce coin comme votre Rating. Vos points de réputation sont le nombre à deux ou trois chiffres affiché dans **Market**, sous **REPUTATION**. Ce sont deux nombres distincts qui bougent pour des raisons différentes, et [Glossaire](FR-Glossary) les sépare comme il faut.

## Si quelque chose cloche

- **« J'ai lancé AMS2 moi-même et l'application ne s'est jamais raccrochée »** — le jeu ne lit le fichier du mod qu'au démarrage, et ce fichier n'est dans votre dossier que tant que l'application est ouverte. Appuyez sur **Play** et laissez l'application faire.
- **« Je veux lancer en VR sans ouvrir l'application d'abord »** — impossible. Le lien se fait avant le démarrage du jeu, à plat comme en VR.
- **« La fenêtre sans bordure me coûte des images et je veux le plein écran »** — il n'y a pas de mode plein écran. Essayez plutôt **Settings** → **Performance** → **Most cars on track**.
- **« Le jeu a des à-coups toutes les quelques secondes quand l'application est accrochée »** — **View log** dans **Settings** → **Support** nomme la partie du mod qui prend trop de temps sur ces images. En VR, vérifiez que Shared Memory est bien activé : sans lui, le panneau du casque continue de recopier pendant toute la course au lieu de se rétracter.
- **« AMS2 gèle une minute quand j'appuie sur Race »** — **Low RAM (experimental)**, en bas à gauche de l'écran **Play**. Cela s'applique au lancement suivant du jeu.
- **« Ma compensation de mouvement s'arrête quand c'est l'application qui lance le jeu »** — elle a besoin du mode OpenXR d'AMS2, que seul le sélecteur de Steam propose. Réglez le runtime sur **Choose in Steam**, et attendez-vous à ce que le panneau du casque reste éteint sur cette voie.
- **« J'ai pris une pénalité dans la voie des stands et l'application a fait comme si de rien n'était »** — elle ne lit pas les pénalités. Votre course propre est jugée sur les contacts, les tours invalidés, les drapeaux noirs et les dégâts ; la pénalité n'atteint le mod que par la position à laquelle vous terminez.
- **« J'ai terminé devant quelqu'un et l'application nous met dans l'autre sens »** — le mod enregistre le classement en direct à la fin de la course : une pénalité en temps ajoutée après le drapeau n'y est donc pas.
- **« J'ai changé de nom et le classement me compte deux fois »** — renommer la fiche fusionne sur-le-champ ; un changement de nom Steam fusionne à la prochaine fois que le mod le voit. Si les deux noms ont marqué dans la même manche, seul le meilleur résultat survit à la fusion.
- **« J'ai couru et une autre série est passée en DNF »** — leurs jours occupés se chevauchaient. La boîte **Schedule conflict** le dit avant que vous ne lanciez, et **Race anyway** est le bouton qui l'accepte.
- **« Les deux courses étaient des jours différents et l'une est quand même passée en DNF »** — un gros week-end retient les jours autour, pas seulement le sien. Les marques ⚠ dans **Race** montrent les jours qu'une manche prend réellement.
- **« L'autre course du jour affiche maintenant Elsewhere »** — vous avez déjà couru ailleurs ce jour-là. Une course par jour, sauf s'il s'agit du même circuit à un horaire qui ne se chevauche pas.
- **« J'ai signé deux accords qui se télescopent toute la saison, et rien ne m'a prévenu »** — la pastille de télescopage sur une offre ne regarde que les saisons où vous êtes déjà inscrit. Une deuxième signature dans la même fenêtre n'est pas vérifiée avant le changement d'année.
- **« L'application va-t-elle supprimer mes propres fichiers de pilotes IA ? »** — non. Ils sont sauvegardés classe par classe et **Settings** → **Game files** → **Restore originals** vous les rend.
- **« J'ai restauré mes fichiers et les grilles du mod sont revenues »** — elles sont réécrites la prochaine fois que vous jouez. Restaurer n'est pas un interrupteur d'arrêt.
- **« Y a-t-il du coopératif ou du multijoueur ? »** — non, et rien n'est prévu.
- **« Le coin dit REP mais le nombre ressemble à mon rating »** — c'est votre Rating. L'étiquette est fausse et sera corrigée.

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

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
