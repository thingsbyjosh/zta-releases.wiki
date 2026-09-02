# L'horloge et le calendrier

Votre carrière se déroule sur un vrai calendrier daté, et la date ne bouge que si vous la faites bouger.

## Où vit la date

**Race** (l'onglet du calendrier) est votre agenda. Son en-tête affiche **Real series · Calendar** avec la ligne **Continuous clock · manage your schedule**, et la pastille de droite indique le jour actuel : jour de la semaine, date et année. Cliquez sur cette pastille et la liste défile jusqu'à aujourd'hui ; la barre d'accent intitulée **TODAY** marque le même endroit dans la liste. Le **Hub** (l'onglet d'accueil) répète la date à côté de **Next races**.

Ce sont de vraies dates. Les années bissextiles existent, chaque manche tombe un vrai jour de semaine, et lors du changement de saison, chaque manche garde sa place dans le mois plutôt que son numéro : une course disputée le troisième dimanche de juin reste le troisième dimanche de juin l'année suivante, même si la date change.

La liste est groupée par jour, du plus ancien au plus récent, avec le quantième et le mois dans la colonne de gauche. Les jours passés se situent au-dessus de **TODAY**, en grisé. Tout en bas, après un séparateur **SEASON {{year}}**, vous obtenez un aperçu des premières manches de l'année suivante, chacune marquée **NEXT SEASON** ; elles sont grisées et non cliquables.

## Rien ne fait avancer l'horloge, sauf vous

Le temps réel ne touche pas à la date de votre carrière. Laissez l'app ouverte une semaine : vous retrouverez le même jour en revenant. Deux choses la font avancer : courir, et sauter.

Terminer une manche déplace la date au jour de cette manche. Si la manche que vous disputez se trouve des semaines plus loin, l'horloge saute ces semaines avec vous, et tout ce qui est dit plus bas sur les courses manquées s'applique.

Tout le reste passe par la même boîte de dialogue, **Jump forward in time**, accessible depuis :

| Commande | Où | Vous dépose sur |
|---|---|---|
| **NEXT AVAILABLE** | en-tête de **Race**, et **Hub** lorsque vous êtes engagé quelque part | La prochaine course à laquelle vous pourriez réellement participer — ou le premier jour de la **decision week**, si celle-ci arrive avant |
| **NEXT ENROLLED** | en-tête de **Race** | La prochaine manche d'une série où vous êtes déjà engagé |
| **GO TO DATE** | en-tête de **Race**, après les sélecteurs jour / mois / année | La première course à partir de la date choisie |
| **Jump to year {{year}}** | **Race**, une fois que vous approchez de la fin de la liste | La première manche de cette saison |
| **GO TO NEXT EVENT** | une carte **SEASON RESULT** | La prochaine manche de ce championnat |
| **Go to next event of this championship** | **Season end** | La même |

L'horloge ne recule jamais. Aucune commande ne vous ramène à hier, le sélecteur d'année démarre à l'année en cours et court sur huit ans, et les listes de mois et de jours se réduisent pour vous empêcher de choisir un jour déjà passé. Si vous parvenez malgré tout à en régler un, **GO TO DATE** se grise et vous le dit : *Pick a date in the future, not one that already passed.*

Deux détails faciles à manquer à propos de **GO TO DATE**. Choisir une date ne fait rien en soi : seul le bouton ouvre la boîte de dialogue, vous pouvez donc changer d'avis dans les sélecteurs autant de fois que vous voulez. Et la date choisie est un plancher, pas une destination : si ce jour-là n'a pas de course, vous atterrissez sur la première course accessible qui suit. La boîte de dialogue nomme toujours le jour où vous allez réellement arriver : lisez cette ligne plutôt que de supposer.

Vous atterrissez au début du week-end de course, pas le jour de la course. Une manche **Karting & Club** vous dépose le jour de la course ; un week-end **Professional** ou **Works** vous dépose deux jours avant. C'est volontaire : vous arrivez à temps pour vous engager, pas le matin d'une course déjà manquée. Un saut fait toujours avancer l'horloge d'au moins un jour et jamais au-delà du jour de course, si bien qu'un week-end déjà entamé vous laisse quand même à l'intérieur.

## La boîte de dialogue de saut, ligne par ligne

Elle demande deux clics, exprès. Le premier écran vous dit ce que le saut coûte, et seul le second déplace quoi que ce soit.

La première ligne est toujours **You'll land on {{weekday}}, {{date}} {{year}}.** En dessous, quand cela s'applique :

- **That crosses into a new season.** Le changement d'année et tout ce qu'il règle se produisent à l'intérieur de ce saut. Voir [Le changement de saison](FR-Season-Rollover).
- **You will jump over the decision week of {{date}}, when the seats up for grabs are settled. It gets decided without you.** La semaine se déroule quand même à la date prévue ; vous en lisez simplement le résultat à votre arrivée.
- **Races you'll miss**, un bloc rouge listant chaque manche que vous sauteriez, groupée par classe, avec sa série, son circuit et sa date.

Si vous ne sautez rien, vous obtenez à la place **Between now and then you're not enrolled in anything. Nothing lost by jumping there.**

**Continue** vous amène à **Jump to {{weekday}}, {{date}} {{year}}? This can't be undone.** et **Confirm jump** est le clic qui fait avancer l'horloge. **Back** ramène au premier écran.

Deux messages peuvent s'afficher à la place. **There's no race ahead to jump to right now.** signifie que rien n'a été trouvé : pour **NEXT ENROLLED**, cela veut généralement dire que vous n'êtes engagé nulle part, et pour **NEXT AVAILABLE**, qu'il ne reste devant vous ni course ni **decision week**. **The jump didn't go through. Try again.** signale une commande qui a échoué, pas une règle : réappuyez sur le bouton.

## Ce que coûte une course manquée

L'avertissement le dit sans détour : *These races will count as a no-show. Each one means a DNF in the standings, a hit to your reputation and a contract penalty. Miss enough and you risk losing your seat before the season ends.* Autrement dit : chaque absence vaut un DNF au classement, une perte de réputation et une pénalité contractuelle, et en accumuler assez vous fait risquer votre baquet avant la fin de la saison.

Ce qui se passe en coulisses, c'est que la manche se dispute sans vous. Les pilotes IA la courent, le tableau du championnat reçoit ses points, et vous y êtes inscrit dernier, sans point, marqué **DNF**. Cette manche est perdue ; il n'existe aucun moyen d'y revenir.

Le reste dépend de la présence ou non d'un contrat derrière ce baquet. Une manche pour laquelle vous êtes sous contrat fait aussi baisser votre Rating et compte contre votre saison auprès de l'équipe ; à force d'en accumuler, le contrat se rompt de lui-même, ce qui coûte en plus des points de réputation et une indemnité de rupture. Une manche que vous aviez engagée sur vos propres deniers ne vous coûte que le classement, rien d'autre.

Un mot de cet avertissement mérite d'être corrigé, car il s'agit de la même confusion que celle du coin supérieur droit de l'app. Le nombre qu'une absence fait bouger, course après course, est votre **Rating**, celui à quatre chiffres. Le coin de l'app affiche ce nombre à quatre chiffres sous l'étiquette **REP**, et cette étiquette est fausse : c'est votre Rating, pas vos points de réputation. Elle sera corrigée. Vos points de réputation sont le petit nombre affiché dans **Market** (l'onglet du marché des pilotes) sous **REPUTATION**, et la seule chose ici qui y touche est la rupture d'un contrat. [Glossaire](FR-Glossary) détaille la distinction.

## Une course par jour, et ce que « jour » veut dire

Quand une journée contient plus d'une carte, la colonne du jour affiche **One race per day**. C'est à prendre au mot, et cela mord : courez l'une et l'autre devient un **DNF**.

Mais une manche n'occupe pas seulement son jour de course. Elle occupe son week-end, et la part de week-end qu'elle prend dépend de la position de la série sur l'échelle — pas des voitures engagées. **Paddock** (l'onglet du paddock) imprime **TIER {{n}}** sur chaque série et **Tree** nomme les mêmes sept échelons : c'est là que vous vérifiez dans quelle ligne tombe un championnat.

| Position de la série | Jours occupés |
|---|---|
| **Karting & Club** | Le jour de course uniquement |
| De **Grassroots** à **International** | La veille, et le jour de course |
| **Professional** et **Works** | Le jour de course et les deux jours précédents |
| Toute manche courue sur plus de 24 heures | La majeure partie de la semaine, quel que soit le palier |

Deux courses placées à des jours différents peuvent donc quand même se télescoper, et c'est la raison habituelle d'un conflit là où vous n'en attendiez aucun. Seule exception en sens inverse : deux manches sur le même circuit le même jour restent toutes deux ouvertes si leurs heures de départ sont assez éloignées pour faire les deux. Deux circuits différents le même jour ne fonctionnent jamais, quel que soit l'écart des horaires — vous ne pouvez pas être à deux endroits à la fois.

Vous voyez tout cela de trois façons. Les manches en conflit portent la pastille ambre **Clash**, l'en-tête les compte sous **YOUR COMMITMENTS** avec **{{enrolled}} enrolled · {{clashes}} clashes**, et cliquer sur une manche en conflit vous arrête avec **Schedule conflict** : *You already have {{series}} that day. Racing this will mark that race as a DNF. Continue?* Vos choix sont **Race anyway** ou **Cancel**. Rien n'est perdu tant que vous n'avez pas tranché.

Une fois que vous avez couru, les autres manches du jour situées sur d'autres circuits passent en **Elsewhere** pour le reste de la journée. Elles ne reviennent pas : faites avancer l'horloge et elles sont simplement derrière vous. Une deuxième manche sur le **même** circuit reste accessible si son heure de départ laisse la place après celle que vous venez de disputer.

Les manches historiques échappent à tout cela. Elles portent **Free time · no clock** : elles ne déplacent pas la date, n'entrent jamais en conflit avec quoi que ce soit et rien n'entre en conflit avec elles, si bien qu'une manche d'époque peut tomber le même week-end qu'une manche réelle sans rien vous coûter. Voir [**Memories**](FR-Memories).

## Les contrats et votre calendrier

Signer vous engage dans toute la saison de cette série, les droits d'engagement étant pris en charge par l'équipe. Chacune de ses manches apparaît sur votre calendrier avec la mention **Enrolled**, et chacune d'elles est désormais une course où l'on vous attend.

Reste à savoir de quelle saison il s'agit, et c'est là que beaucoup se font piéger. **Paddock** le dit dans son en-tête : **Signing for {{year}}**. Signez pendant la **transfer window** (le mercato) et cette année-là est la suivante : rien n'arrive donc sur votre calendrier le jour de la signature, les manches arrivent quand l'horloge franchit le 31 décembre. Seul un accord portant sur la saison en cours vous engage sur-le-champ.

Une offre dont la saison chevauche une saison où vous êtes déjà engagé porte la pastille ⚠ **Calendar conflict** ; la survoler énumère les collisions : **Clashes with: {{list}}**. Elle lit toute la saison, et pas seulement la prochaine manche : une collision qui n'arrive qu'en août est donc déjà signalée en février. Elle est dessinée dans **Market**, pas sur une fiche de baquet dans **Paddock**, et elle n'est masquée que sur les offres que vous avez déjà refusées — une offre courtisée ou verrouillée par le Rating l'affiche quand même, simplement grisée comme le reste de la carte.

La pastille a un angle mort, et c'est celui qui compte. Elle pèse l'offre contre les manches qu'il vous **reste cette année**. Signez en septembre et l'essentiel de la saison est déjà derrière vous ; signez pendant la **decision week** et il ne reste presque rien à percuter, alors que l'accord porte de toute façon sur l'année suivante. Une offre signée pendant le mercato peut donc ressortir propre et vous offrir malgré tout un agenda saturé de conflits en mars. Avant de signer pendant la fenêtre, ouvrez chaque série dans **Championships** (l'onglet des championnats) et comparez les dates des manches listées sous **THE SEASON**.

Rien ne limite le nombre de contrats que vous détenez, à moins que l'un d'eux ne soit exclusif. Quatre contrats, ce sont quatre calendriers complets superposés, et aucune boîte de dialogue ne vous empêchera de les assembler un par un — chaque signature ne vérifie que les saisons que vous aviez déjà. Si l'agenda paraît intenable après le quatrième, c'est l'agenda que vous avez construit ; la sortie passe par une saison de DNF ou par une rupture.

Et rompre ne vide pas l'agenda. Rompre un contrat vous retire le baquet, le salaire et l'équipe, et vous facture l'indemnité de rupture ainsi que la perte de réputation — mais l'engagement, lui, demeure. Ces manches continuent d'apparaître en **Enrolled** jusqu'à la fin de la saison, et les manquer écrit toujours un **DNF** au classement de ce championnat. Ce qu'elles ne font plus, c'est abîmer votre Rating ou vous coûter un baquet que vous ne détenez plus.

C'est le changement d'année qui remet tout à zéro. Au passage de saison, seules les séries sous contrat dont la saison reste à courir reviennent en engagement, l'engagement pris en charge. Tout ce que vous couriez sur vos propres deniers commence la nouvelle année hors de votre calendrier, et vous y revenez en vous engageant à une course.

## Présaison et dates du marché

La colonne des jours porte aussi les dates propres au marché, car ce sont des journées où vous pouvez avoir besoin d'être présent, même s'il n'y a pas de course.

Le 1er septembre porte une seule ligne, **Paddock open** : le mercato est ouvert à partir de ce jour-là. La fenêtre elle-même n'est pas dessinée jour par jour — trois mois et demi de lignes vides enterreraient le calendrier — et cette unique ligne est donc tout ce que vous en verrez.

La **decision week**, elle, est dessinée jour par jour, parce que ce sont les journées qui décident de votre saison suivante. Elle démarre le 15 décembre, et chaque jour jusqu'à la fin de l'année porte **Teams are deciding**. La lire comme une semaine est ce qui piège : elle ne s'arrête pas au bout de sept jours, elle court jusqu'au 31 décembre.

Votre première saison déroule son propre cycle comprimé en amont. La fenêtre est ouverte dès le premier jour : le 1er janvier porte donc **Paddock open**, et une **decision week** de sept jours court à partir du 15 février. Celle-là se referme bien au bout de sept jours, et les repères ordinaires du 1er septembre et du 15 décembre sont quand même présents plus tard dans la même année.

**NEXT AVAILABLE** traite le premier jour d'une **decision week** comme une destination à part entière : si elle tombe avant la prochaine course accessible, c'est là que le saut s'arrête. Sans baquet, c'est la seule date de l'année où il vaut la peine d'être présent, et c'est ce qui empêche le saut de la survoler jusqu'en janvier.

Les offres vieillissent pendant que l'horloge avance, et un saut les fait toutes vieillir d'un coup. Une carte d'offre indique **Expires in {{n}} wk** et son courrier annonce **{{n}} weeks to reply** ; passé ce délai, elle devient **Offer expired**, avec le motif explicité — *The time to reply ran out, so this seat is no longer yours to take*, ou *This offer belongs to a transfer window that has already closed*. Sauter quatre mois en avant pour rejoindre une course, c'est aussi sauter par-dessus toutes les offres ouvertes sur votre bureau. Voir [Le marché des pilotes](FR-The-Driver-Market) et [**Paddock**](FR-Paddock).

Franchir le 31 décembre déclenche toujours le changement de saison, immédiatement, une fois par année traversée. Il n'existe aucun moyen d'avancer au-delà pour le régler plus tard. Voir [Le changement de saison](FR-Season-Rollover).

## Les événements spéciaux tournent sur une autre horloge

L'horloge de carrière vous appartient. Les **Special events**, eux, tournent sur le temps réel fourni par nos serveurs, d'où leurs cartes décomptées en jours réels — **STARTS IN {{count}} DAYS**, **LIVE · {{count}} DAYS**, **FINISHED** — et d'où le fait qu'avancer votre carrière de six mois n'en ouvre ni n'en ferme aucun. Comme la fenêtre vient du serveur et non de votre machine, une horloge PC mal réglée n'ouvre pas un événement en avance et ne le referme pas en retard, et le décompte continue de tourner correctement pendant que vous jouez hors ligne. Voir [Les événements spéciaux](FR-Special-Events).

## Si quelque chose cloche

- **« J'ai résilié mon contrat et les courses sont toujours sur mon calendrier »** - c'est le fonctionnement prévu. Rompre un contrat retire le baquet, pas l'engagement ; ces manches restent en **Enrolled** jusqu'au changement d'année. Les manquer écrit toujours un **DNF** au classement, même si cela ne touche plus votre Rating.
- **« Le marché ne m'a jamais prévenu que mon calendrier allait se télescoper »** - la pastille ⚠ **Calendar conflict** pèse l'offre contre les courses qu'il vous reste cette année, et un accord signé pendant le mercato porte sur l'année suivante. En septembre et en décembre, il ne reste presque rien à percuter : la pastille se tait et les conflits ressortent en mars. Comparez les dates des manches sous **THE SEASON** dans **Championships** avant de signer.
- **« J'ai pris un DNF pour une course où je n'étais pas engagé »** - vous y étiez engagé. Un contrat vous engage dans toute la saison de la série, et l'engagement survit au contrat.
- **« J'ai signé et rien n'est apparu sur mon calendrier »** - vérifiez **Signing for {{year}}** dans l'en-tête de **Paddock**. Un accord signé pendant le mercato porte sur la saison suivante ; ses manches arrivent quand l'horloge franchit le 31 décembre.
- **« Deux courses le même jour, et l'une est devenue un DNF »** - une course par jour, et une manche occupe tout son week-end, pas seulement sa date. La boîte **Schedule conflict** avait nommé la course que vous abandonniez avant que vous ne confirmiez.
- **« Ces deux-là sont à plusieurs jours d'écart et l'app parle quand même de conflit »** - plus une série est haute sur l'échelle, plus elle prend de week-end. Une manche **Professional** ou **Works** occupe le jour de course et les deux précédents, et une manche courue sur plus de 24 heures occupe la majeure partie de la semaine.
- **« J'ai signé quatre accords et maintenant chaque week-end est un conflit »** - rien ne limite le nombre de contrats détenus, sauf si l'un est exclusif, et chaque signature ne vérifie que les saisons que vous aviez déjà. Comparez les calendriers vous-même avant de signer le suivant.
- **« La decision week tourne encore et on est presque en janvier »** - celle de décembre court du 15 décembre à la fin de l'année, pas sur sept jours. Seule celle du 15 février de votre première saison se referme au bout de sept jours.
- **« J'ai sauté jusqu'à la prochaine course et je suis revenu sans baquet »** - la liste **Races you'll miss** du premier écran du saut est exactement ce que ce saut coûte. Assez de manches manquées sous contrat mettent fin au contrat toutes seules.
- **« J'ai choisi une date et rien ne s'est passé »** - les sélecteurs ne font pas sauter. C'est **GO TO DATE** qui saute, et il reste grisé tant que la date n'est pas complète et située dans le futur.
- **« GO TO DATE m'a déposé ailleurs »** - la date est un plancher. S'il n'y a pas de course ce jour-là, vous atterrissez sur la première course suivante, et la boîte de dialogue nomme ce jour avant que vous ne confirmiez.
- **« NEXT ENROLLED dit qu'il n'y a pas de course devant »** - vous ne détenez aucun engagement avec une manche restant à courir. Utilisez **NEXT AVAILABLE**, qui regarde tout ce à quoi vous pourriez participer.
- **« Mon championnat a disparu le 1er janvier »** - seules les séries sous contrat dont la saison reste à courir sont reportées. Une série que vous engagiez sur vos propres deniers commence l'année hors calendrier ; engagez-vous à l'une de ses courses et vous y êtes de nouveau.
- **« L'événement annonce trois jours restants alors que ma carrière est en août »** - les événements spéciaux tournent sur le temps réel, pas sur le temps de carrière. Votre date de carrière n'a aucun effet sur leurs fenêtres.

## Voir aussi

- [Race](FR-Race)
- [Le Hub](FR-Hub)
- [Contrats](FR-Contracts)
- [Le marché des pilotes](FR-The-Driver-Market)
- [**Paddock**](FR-Paddock)
- [Le changement de saison](FR-Season-Rollover)
- [Championships](FR-Championships)
- [**Memories**](FR-Memories)
- [Les événements spéciaux](FR-Special-Events)
- [Glossaire](FR-Glossary)

---

[English](The-Clock-And-The-Calendar) · [Español](ES-The-Clock-And-The-Calendar) · [Português](PT-The-Clock-And-The-Calendar) · [Italiano](IT-The-Clock-And-The-Calendar) · [Deutsch](DE-The-Clock-And-The-Calendar) · **Français** · [Русский](RU-The-Clock-And-The-Calendar) · [한국어](KO-The-Clock-And-The-Calendar)

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
