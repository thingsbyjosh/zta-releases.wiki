# Où vit votre sauvegarde

Tout ce que Zero to Apex écrit à votre sujet tient dans un seul dossier de votre PC, et chacune de vos carrières y occupe un dossier à elle.

## Le dossier

`%LOCALAPPDATA%\ZeroToApex`. Collez cela dans la barre d'adresse de n'importe quelle fenêtre de l'Explorateur et il s'ouvre ; en toutes lettres, c'est `C:\Users\<votre nom>\AppData\Local\ZeroToApex`. Le raccourci depuis l'application est **Settings** → **Support** → **View log**, qui ouvre le sous-dossier `logs` de ce même endroit. Remontez d'un niveau et vous avez l'ensemble sous les yeux.

| Contenu | Ce qu'il tient |
|---|---|
| `saves\profiles\` | Un dossier par carrière. C'est la partie qui mérite une sauvegarde. |
| `saves\active_profile.txt` | Laquelle de ces carrières se chargera la prochaine fois que vous jouerez. |
| `config.json` | Les réglages qui appartiennent à l'application plutôt qu'à une carrière : la langue, l'emplacement d'installation d'AMS2, le panneau du casque, **Most cars on track**. |
| `account.json` | Votre lien Patreon, pour que **Settings** → **Account** ne le redemande pas à chaque lancement. |
| `logs\` | `zta_support.log` et `zta_engine.log` — les deux fichiers à joindre quand vous signalez un bogue. Ils sont recyclés dès qu'ils grossissent, pour que le dossier n'enfle pas sans fin. Si l'application elle-même meurt au démarrage, elle laisse ici un troisième fichier, `app_panic.log`. |
| `data\` | Photos de voitures, plans de circuits, calendriers, séries et catalogue de skins. Également les événements spéciaux téléchargés depuis internet, gardés ici pour qu'ils fonctionnent encore sans connexion. L'application rafraîchit d'elle-même les calendriers, les séries et les livrées recommandées à la première ouverture après une mise à jour. |
| `cache\` | Ce que le mod a déduit du contenu installé dans votre copie d'AMS2, plus vos choix pack par pack faits dans **Settings** → **Content & DLC**. |
| `telemetry_queue.json` | Les courses qui n'ont pas pu être envoyées à leur fin, en attente du retour de votre connexion. Mettez **Share race data** → **Send race data** sur **Off** et ce qui attendait est supprimé au lieu d'être envoyé. |

Seul `saves\` est irremplaçable. Tout le reste, l'application le reconstruit : supprimez `config.json` et l'assistant de bienvenue se relance, supprimez `data\` et **Settings** → **Game assets** → **Regenerate** remet les images. Supprimer `cache\` ne vous coûte que vos choix de packs, qui reviennent sur **Auto**.

## Trois carrières, trois dossiers

La fenêtre Play, avant qu'elle ne se raccroche à AMS2, affiche **Driver profile** avec trois emplacements. Un emplacement occupé est une carrière, celle que vous jouez porte la mention **Active**, et **Play** reste désactivé tant qu'aucune n'est choisie — *Pick a career, or create one, to start*. Un emplacement vide est un bouton **New career** avec un grand **+** ; appuyez dessus et l'emplacement se transforme en choix de **Career pace** (le rythme de carrière), **Easy**, **Normal** ou **Hard**, et en choisir un crée la carrière et la nomme **Save 1**, **Save 2** ou **Save 3**. Ce rythme est figé pour toute la vie de cette carrière. **Easy** et **Hard** restent ensuite visibles sous forme d'une petite pastille sur l'emplacement ; **Normal** est la valeur par défaut et n'affiche rien.

Le ✕ dans le coin d'un emplacement demande **Delete this profile?**. Confirmez avec **Delete** et le dossier de la carrière part avec : argent, contrats, championnats, journal de courses, tout. Il n'y a ni annulation, ni corbeille.

**Settings** → **Profiles** fait les mêmes trois choses pendant que le jeu est raccroché — **Switch** (changer), **Delete**, qui demande **Delete forever?**, et **Create**, qui vous demande de taper un nom au lieu de le numéroter pour vous — et en ajoute une que la fenêtre Play n'a pas : une carrière peut y être créée en mode **Sandbox**, *everything unlocked from the start plus 10,000,000 CR. No calibration race.* Dans les deux cas le plafond est le même : **Max 3 profiles — delete one to add another.**

Changer de carrière réécrit les grilles d'IA : **Settings** vous dit donc de relancer AMS2 ensuite. Les grilles en piste sont celles que le jeu a lues à son démarrage.

## Ce qui appartient à une carrière, et ce qui n'en dépend pas

Un dossier de carrière contient votre argent et vos voitures avec les livrées dans lesquelles vous les avez achetées, votre contrat avec ses objectifs et ses années restantes, votre messagerie, les négociations en cours, les disputes de baquet et les rivalités, les classements de toutes les saisons que vous avez bouclées, et le journal de courses derrière **Times**. Il contient aussi votre Rating et vos points de réputation, qui sont deux nombres différents.

À savoir avant d'aller chercher l'un ou l'autre là-dedans : le coin supérieur droit de l'application affiche l'étiquette **REP** suivie d'un nombre à quatre chiffres, et **ce nombre est votre Rating, pas vos points de réputation**. L'étiquette est mal placée et sera corrigée. Vos points de réputation sont le nombre plus petit du **Market**, sous **REPUTATION**. [Glossaire](FR-Glossary) dit qui est qui.

Certains réglages vivent eux aussi dans la carrière, et peuvent donc différer entre vos trois : la difficulté adaptative de chaque catégorie, votre choix de **Weather source** et la règle **Safety car / Full Course Yellow**. Le reste — la langue, les chemins vers AMS2, le panneau du casque, **Most cars on track**, votre réponse à **Send race data**, votre lien Patreon — vaut pour toute l'application et est partagé par les trois carrières.

Les infobulles guidées forment un troisième cas. Elles sont mémorisées par l'application elle-même plutôt que dans ce dossier, et par installation plutôt que par carrière : commencer une nouvelle carrière ne les rejoue pas, et copier votre dossier sur un autre PC ne les emporte pas. **Settings** → **Interface tutorial** → **Show again** les fait toutes revenir. Il en va de même pour une poignée de préférences d'application réglées hors de l'assistant, comme **Auto-switch focus**.

## Quand l'écriture a lieu

Il n'y a pas de bouton d'enregistrement. Le mod écrit dès que quelque chose change — une course arbitrée, un contrat signé, une carte achetée, une difficulté ajustée — et il écrit depuis AMS2 : votre carrière n'est donc enregistrée que pendant que le jeu est raccroché. Avant la connexion, l'application se contente de créer le dossier de la carrière et de noter quel emplacement vous avez choisi.

Chaque écriture passe par un fichier temporaire qui remplace ensuite l'ancien en une seule opération : une écriture interrompue laisse donc la sauvegarde précédente entière plutôt que la moitié d'une nouvelle. Un `career.sav.tmp` resté dans un dossier de carrière est le signe visible que le remplacement n'a pas abouti ; l'**Activity log** le dit en toutes lettres.

## Sauvegarder une carrière, ou la déplacer sur un autre PC

Fermez AMS2, puis copiez le dossier de la carrière hors de `saves\profiles\`. Ce dossier, c'est toute la carrière. Pour la restaurer, ou pour l'emporter sur une autre machine, remettez-le dans `saves\profiles\` et il apparaît comme un emplacement dans la fenêtre Play au démarrage suivant. La fenêtre ne dessine jamais que trois emplacements : un quatrième dossier n'est donc tout simplement pas affiché. Faites de la place d'abord.

Ne copiez que les dossiers de carrière quand la destination est un autre PC. Le dossier `ZeroToApex` complet emporte `config.json`, et ce fichier contient le chemin vers AMS2 sur la machine d'où vous l'avez copié ; il n'existe aucun champ de chemin dans **Settings** pour le corriger après coup. Si vous avez tout copié et que l'application ne se raccroche jamais au jeu, supprimez `config.json` et relancez l'assistant de bienvenue — vos carrières ne sont pas touchées par cette opération.

## Récupérer une carrière d'une version antérieure

La dernière étape de l'assistant de bienvenue, **Your career**, propose **Import existing save** — *Bring a career.sav from a previous build.* Il demande le dossier qui contient `career.sav`, pas le fichier lui-même ; choisissez un dossier qui n'en a pas et il affiche une erreur et reste sur l'étape.

Une sauvegarde importée est copiée dans le dossier `saves\` et apparaît dans la fenêtre Play sous le nom de carrière **Default**. La première fois que vous choisissez cet emplacement, elle est classée dans un dossier de carrière à elle sous `saves\profiles\`, comme n'importe quelle autre. Les sauvegardes de versions plus anciennes sont mises à jour au chargement, en gardant leur difficulté par catégorie, leur mode météo, leurs drapeaux jaunes et leurs contrats.

## Ce que le mod écrit hors de son propre dossier

Votre installation AMS2, et votre dossier utilisateur AMS2.

Il y écrit ses grilles d'IA dans `UserData\CustomAIDrivers`, en sauvegardant tout fichier à vous qu'il doit mettre de côté. **Settings** → **Game files** → **Restore originals** vous les rend et retire ceux du mod ; fermez AMS2 d'abord, et attendez-vous à ce que le mod réécrive ses grilles la prochaine fois que vous jouerez. Les packs de skins que vous déposez sur la fenêtre vont dans les surcharges de livrées personnalisées du jeu, et jamais dans le dossier d'IA, même quand le pack en contient une.

Le mod se charge par ailleurs via un `dinput8.dll` posé dans le dossier du jeu. Il est retiré quand vous fermez l'application, Alt+F4 compris, et le désinstallateur le retire lui aussi — c'est pourquoi ce dernier insiste pour qu'AMS2 soit fermé d'abord, puisque le jeu garde ce fichier ouvert tant qu'il tourne.

Le seul fichier auquel il touche hors de l'installation est la configuration d'affichage du jeu, et seulement si vous le demandez : le **Fix it for me** de l'assistant de bienvenue passe AMS2 en fenêtre sans bordure pour vous et garde une copie de l'original juste à côté.

## Mise à jour, désinstallation, et l'ancien nom de dossier

Installer une nouvelle version ne touche pas à `saves\`. Vos carrières survivent aux mises à jour et aux réinstallations.

Le désinstallateur ne supprime vos carrières que si vous cochez son option de suppression des données de l'application. Laissez-la décochée et le dossier reste en place pour la prochaine installation. Cochez-la et ce dossier ainsi que l'ancien `AMS2Career` sont supprimés définitivement.

Si vous êtes là depuis avant le changement de nom, `AMS2Career`, au même endroit, est cet ancien logis. Au premier démarrage après la mise à jour, l'application renomme tout ce dossier en `ZeroToApex`, et elle ne le fait que tant qu'il n'existe pas encore de dossier `ZeroToApex` — elle ne fusionnera jamais deux dossiers et n'en écrasera jamais un. Si le renommage ne peut pas avoir lieu, le mod continue de lire `AMS2Career` là où il est : votre carrière se charge donc dans les deux cas. Deux dossiers côte à côte signifient que le renommage n'a jamais eu lieu : le mod utilise `ZeroToApex`, et tout ce que vous voulez encore récupérer d'`AMS2Career`, c'est à vous de le déplacer.

## Si quelque chose cloche

- **« J'ai ouvert l'application et ma carrière a disparu »** — regardez quel emplacement porte la mention **Active** dans la fenêtre Play ; il se peut qu'un autre soit sélectionné. Si aucun emplacement n'affiche votre carrière, cherchez son dossier dans `saves\profiles\`. Une sauvegarde absente n'est pas une erreur pour le mod : il démarre simplement une carrière neuve.
- **« L'assistant de bienvenue est revenu après une mise à jour »** — l'application n'a pas pu lire `config.json`, elle redemande donc. Vos carrières sont intactes dans `saves\`. Terminez l'assistant et choisissez votre emplacement.
- **« Il y a un career.sav.tmp dans mon dossier de carrière »** — la dernière sauvegarde n'a pas pu remplacer le fichier précédent. Le précédent est intact, et le coupable habituel est un antivirus ou une synchronisation cloud qui garde le dossier ouvert. Excluez `%LOCALAPPDATA%\ZeroToApex` des deux.
- **« J'ai supprimé le mauvais emplacement »** — il est perdu. Seule une copie que vous avez faite vous-même le ramène.
- **« Il y a deux dossiers et l'un a un nom déformé »** — les noms d'utilisateur Windows avec accents produisaient autrefois un second dossier au nom cassé. Le mod le refusionne dans le bon au démarrage, et la fusion n'écrase jamais un fichier qui existe déjà du bon côté.
- **« Le coin affiche REP mais ce nombre à quatre chiffres n'est pas ma réputation »** — c'est votre Rating. L'étiquette est fausse et sera corrigée. Vos points de réputation sont dans **Market**, sous **REPUTATION**.
- **« Un réglage que j'ai changé apparaît dans mon autre carrière »** — la langue, les chemins, le panneau du casque, **Most cars on track** et votre réponse à **Send race data** sont partagés par les trois. Seuls la difficulté, la météo et le réglage de drapeau jaune appartiennent à une carrière.
- **« Il reste un dossier AMS2Career à côté de ZeroToApex »** — le renommage depuis l'ancien nom n'a jamais eu lieu, parce que le nouveau dossier existait déjà. Rien n'a été fusionné et rien n'a été perdu. Le mod lit `ZeroToApex` ; déplacez à la main ce que vous voulez encore récupérer, application fermée.
- **« L'application est ouverte mais rien ne s'enregistre »** — la carrière n'est écrite que pendant qu'AMS2 est raccroché. Vérifiez l'état de la connexion sur l'écran Play : **Not connected to the game** signifie que rien n'est enregistré.

## Voir aussi

- [Installation](FR-Installing)
- [Mise à jour et désinstallation](FR-Updating-And-Uninstalling)
- [**Settings**](FR-Settings)
- [Créer votre pilote](FR-Creating-Your-Driver)
- [Glossaire](FR-Glossary)
- [Signaler un bug](FR-Reporting-A-Bug)
- [Dépannage](FR-Troubleshooting)

---

[English](Where-Your-Save-Lives) · [Español](ES-Where-Your-Save-Lives) · [Português](PT-Where-Your-Save-Lives) · [Italiano](IT-Where-Your-Save-Lives) · [Deutsch](DE-Where-Your-Save-Lives) · **Français** · [Русский](RU-Where-Your-Save-Lives) · [한국어](KO-Where-Your-Save-Lives)

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
