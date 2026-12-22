# Installation

Zero to Apex s'installe comme n'importe quel autre programme Windows, et à la première ouverture un assistant en cinq étapes trouve votre jeu, vérifie un réglage du jeu et prépare ses images.

## Avant de télécharger

Zero to Apex 0.8.3 nécessite **Automobilista 2 V1.7.0** (builds 1.7.0.24 et 1.7.0.25). Sur la branche `previousbuild` de Steam, gardez la 0.8.2. Si vous faites une mise à jour, sauvegardez d'abord `%LocalAppData%\ZeroToApex\saves`, n'ouvrez plus une carrière mise à jour avec la 0.8.2, et après l'installation allez dans **Réglages** → **Assets du jeu** → **Régénérer**. Voir [Versions et mises à jour](FR-Versions-And-Updates).

Lancez Automobilista 2 une fois et laissez-le arriver jusqu'aux menus. L'étape 2 de l'assistant cherche le dossier utilisateur du jeu à partir du fichier de configuration d'affichage que le jeu écrit à son premier démarrage : sur une machine où le jeu n'a jamais été lancé, il n'y a donc rien à trouver.

Vérifiez aussi votre espace libre. L'étape 4 fabrique les photos de voitures et les plans de circuits depuis votre propre copie du jeu : elle a besoin d'environ 10 Go d'espace temporaire pendant qu'elle travaille et en conserve environ 450 Mo à la fin. L'espace temporaire doit être libre sur le disque que Windows utilise pour ses fichiers temporaires, c'est-à-dire en général votre disque Windows, même si le jeu se trouve ailleurs.

## Récupérer l'installateur

Prenez l'installateur sur la page officielle des versions GitHub, et nulle part ailleurs. Chaque version publie un `SHA256SUMS.txt` à côté de l'installateur, ce qui vous permet de contrôler le fichier avant de l'exécuter. Dans PowerShell, `Get-FileHash <l'installateur> -Algorithm SHA256` affiche l'empreinte de ce que vous avez ; si elle correspond à celle qui est publiée, vous avez bien téléchargé les octets publiés. C'est tout ce qu'une empreinte prouve. Elle ne prouve pas à elle seule qu'un fichier est sain.

Exécutez-le, puis ouvrez **Zero to Apex** depuis le menu Démarrer.

## Avertissements de Windows et antivirus

Le téléchargement est signé. Une autorité de certification a vérifié l'identité qui se trouve derrière : l'invite d'installation nomme donc un éditeur au lieu de dire « inconnu ». Ce qu'elle nomme, c'est le nom légal du développeur, pas la marque — ce type de certificat est délivré à une personne, et « Zero to Apex » n'est donc pas le nom que vous y lirez.

Vous pouvez malgré tout tomber sur l'écran bleu **Windows protected your PC** pendant les premiers téléchargements d'une nouvelle version. Cet écran compte combien de personnes ont déjà exécuté exactement ce fichier, pas ce qu'il contient, et aucun certificat, quel qu'il soit, ne permet de l'éviter. Cliquez sur **More info**, puis sur **Run anyway**.

Certains antivirus vont plus loin et s'en prennent aux fichiers eux-mêmes. Deux caractéristiques de l'application les y invitent. Ses fichiers sont flambant neufs à chaque version et presque personne ne les a encore exécutés, ce qui suffit à un moteur qui note à la réputation. Et pour entrer dans le jeu, elle pose un fichier nommé `dinput8.dll` dans votre dossier Automobilista 2 avant le lancement, c'est-à-dire qu'un dossier de mod écrit dans un dossier de jeu. Ni l'un ni l'autre n'est un verdict sur le contenu. Les verdicts bougent d'ailleurs tout seuls, sans que personne ne touche au code : une version jugée propre peut être signalée un mois plus tard par un moteur et par aucun autre. Si le vôtre proteste, envoyez-nous le libellé exact et le nom du moteur qui l'a dit.

Si quelque chose est bloqué ou disparaît, procédez dans cet ordre :

1. Ouvrez **Protection History** dans la Sécurité Windows et lisez ce qui a été retiré et sous quel nom.
2. Comparez le SHA-256 de l'installateur à la liste publiée avec cette version.
3. S'il ne correspond pas, supprimez-le et téléchargez de nouveau depuis la page officielle des versions.
4. S'il correspond et que vous jugez le blocage injustifié, signalez-le à votre éditeur d'antivirus comme faux positif. C'est ce qui fait corriger le problème pour tout le monde, et pas seulement pour vous.

Sortez de quarantaine tout ce qui s'y trouve déjà avant de lancer l'application. Un fichier mis en quarantaine puis restauré à moitié est la cause habituelle de l'erreur d'outil d'extraction endommagé à l'étape 4.

Si, après tout cela, vous décidez de créer une exception, trois dossiers couvrent les fichiers que l'application écrit : le dossier où vous l'avez installée, `%LOCALAPPDATA%\ZeroToApex`, où vivent votre carrière, vos réglages et vos journaux, et votre dossier de jeu Automobilista 2, où ce fichier de chargement séjourne pendant que vous jouez, aux côtés des fichiers de grilles d'IA que le mod écrit et des skins que vous installez via l'application. Excluez ces dossiers, pas un disque entier, et jamais à la place d'une vérification préalable de l'empreinte.

## Les cinq étapes

L'en-tête les compte, de **Step 1 of 5** à **Step 5 of 5**, avec des points à côté. **Continuer**, en bas à droite, reste grisé tant que l'étape en cours n'est pas satisfaite, et **Précédent** vous ramène à la précédente.

**1. Langue.** Choisissez-en une ; l'app démarre dans la langue de votre système. Toute l'app change dès que vous appuyez, assistant compris. Plus tard, vous la changez avec le bouton drapeau de la barre supérieure.

**2. Finding Automobilista 2.** Deux lignes, **Installation du jeu** et **Dossier utilisateur AMS2**. Chacune affiche à gauche le chemin trouvé et à droite une pastille d'état ; un **Trouvé** vert sur les deux et vous en avez fini ici. La détection ne cherche Steam lui-même que dans ses deux emplacements standard sous Program Files, sur votre disque C: ; le jeu peut ensuite résider sur n'importe quel disque, puisque l'application suit à partir de là la liste de vos bibliothèques Steam. C'est un client Steam installé à un endroit inhabituel qui fait revenir la recherche bredouille. Quand une ligne affiche **Introuvable**, appuyez sur **Choisir un dossier…** et désignez-le vous-même. L'assistant contrôle ce que vous avez choisi et vous prévient si ce n'est pas le bon dossier : **Impossible de trouver AMS2AVX.exe ici.** pour l'installation, et **Impossible de trouver graphicsconfigdx11.xml ici. Lance le jeu une fois, puis réessaie.** pour le dossier utilisateur, message que vous obtenez quand le jeu n'a jamais été lancé. **Continuer** reste éteint tant que les deux lignes ne sont pas au vert.

**3. Display requirement.** L'application s'explique ici : **L'app recouvre la fenêtre du jeu en mode gestion, donc AMS2 doit tourner sans bordure.** Si vous êtes déjà réglé comme il faut, vous obtenez **Le mode sans bordure est activé.** et vous pouvez avancer. Sinon, vous obtenez **AMS2 n'est pas en mode sans bordure.** et deux boutons. **Corrige-le pour moi** change le réglage pour vous, après avoir gardé une copie de votre configuration d'affichage d'origine. **Revérifier** relit le réglage : c'est ce que vous appuyez après l'avoir changé vous-même dans le jeu. Le jeu doit être fermé pour que l'application touche à ce fichier, et tant qu'il est ouvert vous obtenez **Ferme AMS2 d'abord pour que je puisse modifier la config d'affichage.** et le bouton de correction est désactivé. **Continuer** ne s'allume pas tant que l'application ne lit pas « sans bordure », et il n'existe aucun moyen de passer cette étape sans cela.

**4. Prepare game assets.** Appuyez sur **Générer maintenant** et l'opération démarre, avec une barre de progression et une ligne qui nomme ce qu'elle décompresse et convertit, un bouton **Annuler** en dessous. Comptez trois à six minutes. Les images sont fabriquées depuis votre propre installation ; rien du jeu n'est redistribué. Vous pouvez sauter l'étape entièrement en appuyant sur **Continuer**, auquel cas l'application tourne avec des images provisoires et vous générerez les vraies plus tard depuis **Réglages**, sous **Assets du jeu**, avec **Régénérer** — cet onglet n'apparaît qu'une fois l'application raccrochée au jeu. Ce que vous ne pouvez pas faire, c'est avancer pendant que la génération tourne.

**5. Your career.** Trois cartes, et la carte est le bouton : il n'y a pas de **Continuer** à cette étape. Seul **Importer un save existant** fait vraiment quelque chose ici. Il ouvre un sélecteur de dossier pour récupérer une carrière d'une version antérieure : choisissez le dossier qui contient le `career.sav`, pas le dossier au-dessus, et l'application copie ce fichier dans son propre dossier, sous `%LOCALAPPDATA%\ZeroToApex`. Si le dossier choisi ne contient aucune sauvegarde, l'assistant le dit sur-le-champ — même si ce qu'il affiche aujourd'hui est un code court, pas une phrase. Si la sauvegarde vient d'une version que le moteur ne sait plus lire, vous ne l'apprendrez que plus tard, au moment du chargement. **Nouvelle carrière** et **Juste explorer** se contentent tous deux de fermer l'assistant et de vous laisser sur le même écran, qui est l'endroit où la carrière elle-même est créée.

Tout ce que vous avez choisi est écrit dans `%LOCALAPPDATA%\ZeroToApex`. L'assistant ne se relance pas, sauf si cette configuration disparaît, revient illisible, ou ne contient plus de chemin vers votre jeu.

## Quand l'étape 4 échoue

Les échecs apparaissent en rouge sous l'étape, et l'application remplace le vidage technique brut par quelque chose sur quoi vous pouvez agir. Il y en a trois qu'elle reconnaît nommément.

| Ce qu'elle dit | Que faire |
|---|---|
| **The extraction tool needs the .NET Runtime for 64-bit Windows, and it is not installed on this PC.** | Installez le .NET Runtime en prenant bien la version x64. Le message donne le lien vers la page de téléchargement. |
| **Espace disque temporaire insuffisant (~10 Go nécessaires pendant la génération).** | Libérez de l'espace sur le disque que Windows utilise pour ses fichiers temporaires, qui n'est pas forcément celui où vous avez installé. |
| Un message disant que l'outil d'extraction livré avec l'application est endommagé et ne peut pas démarrer | Une installation interrompue, ou un antivirus qui en a mis une partie en quarantaine. Le message se termine par la marche à suivre : **Reinstall the app — and if your antivirus flags it, allow the install folder — then try again.** |

Tout le reste apparaît sous la forme **Generation failed:** suivi de la raison sous-jacente. Copiez cette ligne rouge avant de quitter l'étape : l'assistant l'affiche, il ne la range nulle part. La même opération lancée plus tard depuis **Réglages** signale plutôt **Failed:**, et celle-là est consignée dans le **Journal d'activité** — **Réglages**, **Support**, **Voir le journal** ouvre le dossier contenant les fichiers à joindre à un signalement de bogue.

**Réessayer** relance toute l'étape. On peut la relancer sans risque : les images qui existent déjà sont conservées et seules les manquantes sont fabriquées. Les fichiers temporaires sont nettoyés à chaque sortie, y compris en cas d'annulation.

## Ce que vous voyez ensuite

Terminer l'assistant ne vous dépose pas dans une carrière. Il vous laisse sur l'écran de lancement, qui affiche **Pas connecté au jeu** et ne montre aucun onglet, parce que rien dans la carrière ne fonctionne tant que l'application et Automobilista 2 ne sont pas raccrochés l'un à l'autre.

Vos carrières vivent ici, sous **Profil de pilote**, dans trois emplacements. Un emplacement vide affiche **+ NEW CAREER** ; appuyez et l'emplacement devient **Rythme de carrière**, et choisir **Facile**, **Normal** ou **Difficile** crée la carrière. On peut le changer plus tard dans **Réglages** : il met à l'échelle l'argent, la REP et l'XP que vous gagnez, et ne touche pas à l'IA en piste. Tant qu'aucun emplacement n'est sélectionné, **Jouer** est grisé et la ligne en dessous affiche **Choisis une carrière, ou crées-en une, pour commencer**.

**Jouer** est la seule porte d'entrée. Il pose le fichier du mod dans votre dossier de jeu puis lance AMS2 via Steam. Un jeu que vous avez lancé vous-même depuis Steam est un Automobilista 2 ordinaire, et l'application vous proposera de le relancer.

Une fois relié et l'app affichant ses onglets, regardez le coin supérieur droit. Il montre votre nom et, en dessous, **COTE** avec un nombre à quatre chiffres. Les points de réputation sont un nombre à part, affiché comme **REP** dans **Résultats**.

## Si quelque chose cloche

- **« L'assistant est revenu alors que j'avais déjà tout configuré »** — l'application ne le saute que si son fichier de configuration se relit proprement ; un `%LOCALAPPDATA%\ZeroToApex` manquant ou corrompu vous renvoie donc au départ. Votre sauvegarde est un fichier distinct et n'est pas perdue pour autant.
- **« L'étape 2 ne trouve pas mon jeu alors que je le possède »** — la détection ne cherche que dans les deux emplacements d'installation standard de Steam. Utilisez **Choisir un dossier…** et désignez le dossier qui contient le jeu.
- **« La ligne du dossier utilisateur reste rouge »** — cette ligne cherche un fichier que le jeu écrit à son premier lancement. Lancez Automobilista 2, arrivez jusqu'aux menus, fermez-le, puis appuyez de nouveau sur **Choisir un dossier…**.
- **« Corrige-le pour moi ne fait rien »** — le bouton est désactivé tant que le jeu tourne, avec **Ferme AMS2 d'abord pour que je puisse modifier la config d'affichage.** en dessous. Fermez le jeu et appuyez sur **Revérifier**.
- **« L'étape d'import m'a montré un code court au lieu d'une phrase »** — cela veut dire que le dossier choisi ne contient pas de `career.sav`. Choisissez le dossier qui contient le fichier, pas celui au-dessus.
- **« La génération des images s'est arrêtée dès le début »** — lisez la ligne rouge plutôt que de relancer à l'aveugle. Runtime manquant, espace temporaire insuffisant et outil d'extraction endommagé se disent chacun explicitement, et chacun demande une solution différente.
- **« Tout est installé, mais toutes les voitures se ressemblent »** — vous avez sauté ou annulé l'étape 4, vous êtes donc sur des images provisoires. **Réglages**, **Assets du jeu**, **Régénérer**.
- **« Mon antivirus a supprimé quelque chose pendant l'installation »** — sortez-le d'abord de quarantaine, puis vérifiez le SHA-256 de l'installateur contre la liste de la version avant de réinstaller.
- **« Mon antivirus dit que c'est un virus. Est-ce sans danger ? »** — vérifiez d'abord l'empreinte contre `SHA256SUMS.txt` : cela vous dit que personne n'a échangé le fichier en chemin. Signalez ensuite la détection à votre éditeur comme faux positif, et envoyez-nous le libellé et le nom du moteur. Ce n'est qu'après cela qu'une exception vaut la peine d'être créée, et seulement pour les trois dossiers cités plus haut.

## Voir aussi

- [Configuration requise et compatibilité](FR-Requirements-And-Compatibility)
- [Se raccrocher à AMS2](FR-Linking-With-AMS2)
- [Réglages AMS2 obligatoires](FR-Required-AMS2-Settings)
- [Créer votre pilote](FR-Creating-Your-Driver)
- [Où vit votre sauvegarde](FR-Where-Your-Save-Lives)
- [Mise à jour et désinstallation](FR-Updating-And-Uninstalling)
- [Réglages](FR-Settings)
- [Dépannage](FR-Troubleshooting)
- [Signaler un bug](FR-Reporting-A-Bug)
- [Glossaire](FR-Glossary)

---

[English](Installing) · [Español](ES-Installing) · [Português](PT-Installing) · [Italiano](IT-Installing) · [Deutsch](DE-Installing) · **Français** · [Русский](RU-Installing) · [한국어](KO-Installing)

_Zero to Apex 0.8.3 - page reviewed 2026-12-22._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
