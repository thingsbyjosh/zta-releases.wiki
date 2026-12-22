# Lire vos résultats

L'écran qui solde une course : où vous avez fini, ce que cela rapporte, et ce que cela déplace dans votre carrière.

## Le résultat attend que vous quittiez la course

Franchir la ligne n'ouvre pas **Résultats** (l'écran de résultats). Terminer une course et quitter une course sont deux gestes distincts dans Automobilista 2, et l'app attend le second.

Pendant que vous pilotez, l'app reste sur **Course lancée**, avec **En attente de la fin de la course…** en dessous. Dès que votre course est enregistrée, le titre passe au vert et devient **Course enregistrée**, accompagné de la ligne *Ton résultat est arrivé. Quitte la course dans Automobilista 2 pour revenir au menu principal : il s'ouvre ici.* Quittez la session jusqu'à ce qu'AMS2 soit revenu à son menu principal, et l'app repasse au premier plan avec **Résultats** ouvert. Si vous aviez laissé l'app en fenêtre plutôt qu'en plein écran, elle revient en fenêtre, au même endroit et à la même taille. Si vous avez désactivé **Changement de focus auto** dans **Réglages**, l'app ouvre **Résultats** là où elle est et attend que vous la rameniez vous-même.

Une seule chose court-circuite l'attente. Si AMS2 cesse de répondre — parce que vous l'avez fermé, ou parce qu'il a planté en sortant — l'app lui laisse quelques secondes puis affiche le résultat malgré tout, plutôt que de vous laisser devant un écran qui vous demande de quitter une course qui n'existe plus.

Si vous revenez au menu principal d'AMS2 sans résultat, parce que vous avez abandonné la course en cours de route, l'app laisse tomber l'attente et vous ramène à l'onglet d'où vous étiez parti, sans rien écrire. Cela ne vous coûte rien non plus : les droits d'engagement, l'inscription au championnat et la manche elle-même sont facturés au moment où le résultat tombe, si bien qu'une course lancée puis abandonnée laisse la manche exactement où elle était dans **Course** (l'onglet du calendrier). Pour que ce mécanisme se déclenche, il faut que la course ait démarré au moins une fois. Si vous avez fait demi-tour alors qu'AMS2 était encore dans ses menus, l'app n'a rien à constater et continue d'attendre : utilisez **Précédent** pour sortir.

## Quand le résultat est pris

Votre course est notée dès que deux choses sont vraies en même temps : vous êtes sorti de la voiture, et la course est finie pour tous — le vainqueur a franchi la ligne et toutes les voitures encore en piste l'ont franchie après lui, ou ont abandonné.

Cela signifie que le résultat arrive en général jusqu'à un tour après que vous avez vous-même franchi la ligne. L'app attend que le reste du plateau termine son dernier tour, pour que chaque voiture entre au classement avec ses vrais tours, temps et position.

Si vous quittez la voiture alors que la course continue, l'app retient le résultat au lieu de l'écrire trop tôt, et le rafraîchit jusqu'à ce que la dernière voiture passe. Si vous sortez de la session avant, elle solde à partir de la dernière image qu'elle avait, si bien qu'abandonner et quitter directement vers le menu vous donne quand même une course enregistrée plutôt que de perdre la manche — avec les voitures encore en piste saisies en plein tour (voir la section sur les tours de retard ci-dessous).

Trois règles décident de ce qui entre au classement.

- **Rentrer au garage compte comme un abandon.** Retourner au stand et mettre fin à votre course ne vous rapporte rien au championnat, déclenche toute clause de sponsor qui sanctionne un abandon, et marque votre ligne **DNF** dans la grille complète, dans **Temps** (l'onglet du journal de courses). La même règle vaut pour l'IA : un rival qui gare sa voiture ne prend pas les points de la place qu'il occupait.
- **La voiture de sécurité et les places vides n'apparaissent jamais.** Ce ne sont pas des pilotes : ni classement, ni points.
- **L'app n'enregistre que la course qu'elle a lancée.** Si la course qui se termine se dispute sur un autre circuit ou dans une autre classe que celle configurée par l'app — vous avez changé quelque chose dans le jeu, ou lancé votre propre Custom Race alors que l'app était armée — elle est ignorée et rien n'est écrit.

Dans une course multiclasse, le grand chiffre est votre position **dans votre propre classe**. Votre place au général apparaît en dessous, sous la forme **P7 of 30 overall**. Un DNF fait exception : il est écrit avec votre position au général, et la ligne de classe n'apparaît pas.

## Votre arrivée

Le haut de l'écran affiche votre position en très gros caractères, avec **Position**, **Grille** et la taille du plateau en dessous. Dans une course multiclasse, cette taille correspond aux voitures de votre classe. À côté figurent votre classe, votre voiture et le circuit.

## Timing

**Temps total** est la somme de vos tours. **Meilleur tour** est votre propre meilleur tour en course. **Écart avec le leader** est l'écart final avec le vainqueur de votre classe, et il se lit de trois façons : un temps si vous avez terminé dans le même tour, **+N L** si vous aviez des tours de retard, et **—** quand il n'existe pas de valeur fiable. La ligne disparaît complètement quand vous gagnez, faute de référence à mesurer.

## L'argent

Toute ligne non nulle est affichée, et les lignes visibles font toujours le total du **Net**.

| Ligne | Ce que c'est |
|---|---|
| **Prime** | Versé pour votre position finale. Toujours affiché, même à zéro. |
| **Course propre** | Une prime qui s'ajoute au gain, uniquement si la course a été propre. |
| **Prime de résultat** | Versé par votre contrat quand vous remplissez ses conditions de résultat. |
| **Salaire** | Ce que votre contrat vous paie pour la course. |
| **Versement du sponsor** | Un objectif de sponsoring atteint pendant cette course. |
| **Couverture** | La part des frais de la course prise en charge par votre équipe. |
| **Inscription** | Le coût de l'engagement à la manche. |
| **Frais d'inscription à la saison** | Sur sa propre ligne, marqué **déjà payé** : il a été facturé plus tôt et ne fait pas partie du net. |
| **Pénalité pour changement d'équipe ou de voiture en cours de saison** | Sur sa propre ligne, marqué **déjà payé** et hors du net, avec une note de réputation. |
| **Coûts** | Pneus, carburant, fluides et assurance pour la course. |
| **Deductible** | Votre part de la facture de réparation, la franchise. Une course propre y laisse à peine une trace. |
| **Déplacements** | Le déplacement depuis le circuit précédent jusqu'à celui-ci. |

Le détail dit aussi qui couvre chaque coût : vous, votre **équipe** ou le sponsor. Les montants sont écrits en Cr. Les cartes de sponsors ajoutent leurs propres lignes, nommées d'après la marque ou la remise appliquée. **Net** est ce qui a réellement bougé dans votre solde.

## Sponsors

Le panneau **Sponsors** n'affiche que les cartes qui ont fait quelque chose. Une carte qui s'est déclenchée est dessinée en couleurs pleines, une carte arrivée à terme porte la mention **Expirée**, et une carte perdue à cause de sa clause porte **Lost**. Les cartes qui sont simplement restées en place ne sont pas dessinées du tout : un panneau absent signifie donc qu'aucune de vos cartes n'a été déclenchée cette course-là.

## ELO, REP, EXP et Balance

Quatre encadrés, chacun avec la valeur avant la course, la valeur après, et l'écart. **ELO** affiche votre lettre de palier à côté de l'étiquette. **REP** est teinté de la couleur de votre palier de réputation.

En course multiclasse, votre Rating ne compte que les pilotes de votre catégorie. Les deux premiers sont les nombres que tout le monde confond, et c'est le seul écran qui les met côte à côte pour que vous voyiez qu'ils ne sont pas la même chose. **ELO** est votre niveau sportif : quatre chiffres, et il bouge selon ceux que vous avez devancés. **REP**, ce sont les points de réputation : ils partent de zéro et bougent selon votre place à l'arrivée.

**À propos du coin supérieur droit.** Sur chaque écran, l'app affiche votre nom avec l'étiquette **COTE** et un nombre. C'est votre Rating, le même chiffre que la valeur **après** de l'encadré **ELO**. L'encadré **REP** est votre réputation, un autre nombre.

**EXP** correspond à l'expérience que cette course rapporte vers votre prochain niveau de carrière, et le panneau **Palier suivant** dessine la même chose sous forme de barre, avec votre niveau actuel, le suivant, et vos XP face au seuil à atteindre. **Solde** correspond à vos crédits.

## Championnat, ou course isolée

Si la course était une manche de championnat, la colonne de droite porte le nom de la série, une pastille verte **+N pts**, votre place au tableau sous l'intitulé **Position**, et le top 5 du classement avec votre ligne surlignée si vous y figurez. Ce tableau fait foi : il est calculé avec le barème propre à cette série, et une course non terminée n'y rapporte rien.

Si la course ne faisait pas partie d'un championnat, l'écran tient sur une seule colonne et se termine par **Course indépendante**.

## Les deux encadrés qui vous demandent quelque chose

**Comment c'était** pose la question *Comment était le rythme de l'IA ?* sur une échelle en cinq crans, de **Beaucoup trop facile** à **Beaucoup trop difficile**. Choisir un cran constitue toute la réponse, et l'encadré est enregistré dès ce choix. Ce n'est qu'ensuite que le reste s'ouvre : **Un détail en particulier ? (facultatif)** et ses motifs, plus une ligne qui vous dit où part la réponse — *Your answer goes out with this race when you leave this screen* si le partage est activé, ou *Sharing is off, so this stays on your machine and only tunes your own game* dans le cas contraire. Le bouton **Send** confirme que la réponse est déjà enregistrée ; ce n'est pas lui qui l'enregistre.

**Écart inhabituel** n'apparaît que si l'écart de rythme était trop extrême pour être pris au pied de la lettre. Il vous indique de combien vous avez tourné plus vite ou plus lentement que l'IA qui se battait pour le podium, et propose le niveau d'IA qu'il aurait réglé s'il avait fait confiance à la mesure. Le premier bouton porte ce niveau — **Set it to 95**, par exemple — et fait le saut ; l'encadré affiche ensuite **AI level set to 95.** **C'était ponctuel** laisse votre niveau tel quel et le dit : **Left at 90. That race does not count toward the difficulty.** Refuser n'équivaut pas à faire compter la course normalement : dans les deux cas, la mesure aberrante est écartée.

Quand l'encadré ajoute *If you do not answer, this race will not count toward the adaptive difficulty*, c'est à prendre au pied de la lettre : la mesure a été mise de côté, et partir sans appuyer sur l'un des deux boutons jette aussi la course.

Les deux encadrés disparaissent dès que vous quittez l'écran. Le classement et la barre de progression, vous pourrez les revoir dans **Championnats** et sur l'**Accueil** (l'onglet d'accueil) ; ces deux encadrés-là, non.

## Où va la course ensuite

La seule façon de quitter l'écran est **← Back**, en haut à gauche. Malgré son nom, il vous fait avancer : vers la **Boutique de sponsors** si vous avez fini sur le podium, directement vers **Course** sinon. C'est finir dans les trois premiers de votre catégorie qui ouvre la boutique, et une course non terminée ne compte jamais, quelle que soit la position classée. Les nouvelles licences gagnées par un résultat sont affichées à l'écran (**Nouvelle licence**).

Ensuite, la course vit à trois endroits. **Temps** conserve le journal — date, circuit, classe, votre résultat, meilleur tour et temps de course — et ouvrir une ligne montre la grille entière. **Accueil** liste les dernières sous **Derniers résultats**. **Championnats** reporte le classement.

Les noms de circuits correspondent ici à ceux du calendrier.

Si la course était un essai de recrutement, vous n'avez pas cet écran du tout. Vous obtenez le verdict, **Passed** ou **Failed**, avec votre position face à l'objectif.

## Les tours de retard et la colonne GAP

Ouvrez une course dans **Temps** : la colonne **GAP** affiche l'écart avec le vainqueur, avec **+N L** pour les voitures doublées. Le pied de tableau le précise : *Race time = sum of laps · gap to the winner (laps down shown as +N L)*.

Si vous avez quitté la session avant que tout le plateau ait fini, les voitures qui bouclaient encore leur dernier tour sont enregistrées avec un tour de moins qu'elles n'en auraient eu. L'app sait quelles lignes sont des résultats définitifs et lesquelles ne le sont pas, et elle ne dira pas qu'une voiture est à un tour sur la foi de ce tour inachevé : une voiture encore en piste et un tour derrière sur le papier affiche **—**, pas **+1 L**. Un tiret veut dire « pas d'écart fiable », pas « à un tour ».

Les lignes DNF affichent **DNF** à la place de la position, et un tiret pour l'écart. Le temps en violet dans **MEILLEUR TOUR** est le meilleur tour de la course.

## Pénalités

Le mod ne touche pas aux règles de pénalités d'AMS2. Les limites de piste, la vitesse dans les stands, les drive-through et la sévérité avec laquelle tout cela est appliqué restent ce que votre propre jeu prévoit, et l'app n'ajoute, ne retire ni n'adoucit jamais une pénalité.

Ce qu'elle fait, c'est recopier le classement tel que le jeu l'annonce au moment du règlement. Une pénalité purgée en course est déjà dans cet ordre d'arrivée : elle atterrit donc dans votre résultat. Tout ce que le jeu applique au classement après cet instant n'est pas vu, et votre position dans l'app reste celle que vous aviez en franchissant la ligne.

Une pénalité ne rend pas non plus une course sale à elle seule. La ligne **Course propre** se décide sur les contacts, un tour invalidé, un drapeau noir ou de gros dégâts aérodynamiques, et un excès de vitesse dans la voie des stands n'est rien de tout cela.

## Si quelque chose cloche

- **« J'ai terminé et l'app attend toujours. »** Lisez le titre de l'écran d'attente. **Course enregistrée** signifie que le résultat existe et que l'app attend que vous quittiez la course dans AMS2 pour revenir à son menu principal. **Course lancée** signifie que la course n'a pas encore été enregistrée : vérifiez que le vainqueur a bien franchi la ligne, et regardez en haut de l'app si le bandeau orange **Shared Memory désactivée dans AMS2** est présent.
- **« La course n'a pas compté du tout. »** Deux causes habituelles. Shared Memory était désactivé ou a cessé de se mettre à jour, et le mod n'a donc pas pu voir le départ ni l'arrivée ; ou bien la course disputée n'était pas celle configurée par l'app, parce que le circuit ou la classe avaient changé. **Réglages** → **Support** → **Journal d'activité** dit laquelle des deux.
- **« Je suis rentré au stand, j'ai passé la fin en accéléré, et le résultat est faux. »** Rentrer au garage compte comme un abandon : la position affichée n'est donc pas une position d'arrivée, elle ne rapporte rien au championnat et ne paie aucune prime de course propre. Si vous voulez que l'arrivée compte, roulez jusqu'au drapeau. Si vous voulez en finir plus tôt, utilisez le **Simulate to end** du jeu *au lieu de* rentrer au garage — c'est à cela que sert l'astuce de chargement *Finished early? Press 'Simulate to end' to settle the race*. Ce que l'app écrit, c'est l'état que le jeu lui transmet au règlement, et un retour au garage est un abandon aux yeux du jeu.
- **« Tout le monde derrière moi est marqué à un tour. »** Ça ne devrait pas. Le résultat attend que toutes les voitures aient fini, si bien que celles derrière vous sont enregistrées avec les tours qu'elles ont vraiment faits. Un tiret, c'est l'app qui dit qu'elle n'a pas pu mesurer l'écart, pas qu'elles avaient un tour de retard, et il n'apparaît que si vous avez quitté la session avant la fin du plateau. Si vous voyez **+1 L** sur des voitures qui vous suivaient de près, c'est l'ancien comportement : mettez à jour.
- **« J'ai pris une pénalité pour excès de vitesse aux stands et l'app l'a ignorée. »** L'app enregistre l'ordre annoncé par le jeu au moment du règlement. Les pénalités purgées en piste y sont déjà ; celles appliquées au classement après coup, non.
- **« La pastille de points et le tableau du championnat ne sont pas d'accord. »** Le tableau fait foi. Il applique le barème de cette série et de cette époque, imprimé au-dessus du tableau dans **Championnats**, et une course non terminée n'y rapporte rien.
- **« Je ne suis jamais sorti des menus d'AMS2 et l'app reste bloquée en attente. »** L'app n'abandonne que les courses qu'elle a vues démarrer. Appuyez sur **Précédent** sur l'écran d'attente pour sortir : rien n'est écrit et la manche reste où elle était.
- **« Results affiche No result yet. »** L'écran s'est ouvert sans course soldée derrière lui. Disputez une course ; si l'une vient de se terminer et que le message persiste, le journal sous **Réglages** → **Support** donne la raison.
- **« Il n'y a pas de tableau de championnat. »** La course n'était pas une manche de championnat. Le bas de l'écran le dit : **Course indépendante**.
- **« Mes vieilles courses ont disparu de Times. »** Le journal conserve les 80 dernières courses, pas toute la carrière.

## Voir aussi

- [Temps de course](FR-Times)
- [Championships](FR-Championships)
- [L'argent](FR-Money)
- [Les cartes de sponsors](FR-Sponsor-Cards)
- [La boutique de sponsors](FR-Card-Shop)
- [Difficulté et IA adaptative](FR-Difficulty-And-Adaptive-AI)
- [Glossaire](FR-Glossary)
- [Votre première course, du début à la fin](FR-Your-First-Race-Start-To-Finish)
- [La course d'essai](FR-Tryouts)
- [Dépannage](FR-Troubleshooting)
- [Limites connues](FR-Known-Limitations)

---

[English](Reading-Your-Results) · [Español](ES-Reading-Your-Results) · [Português](PT-Reading-Your-Results) · [Italiano](IT-Reading-Your-Results) · [Deutsch](DE-Reading-Your-Results) · **Français** · [Русский](RU-Reading-Your-Results) · [한국어](KO-Reading-Your-Results)

_Zero to Apex 0.8.3 - page reviewed 2026-12-22._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
