# Signaler un bug

Un signalement qui aboutit à une correction a quatre parties : ce que vous attendiez, ce qui s'est passé à la place, à peu près quand cela s'est passé, et les deux fichiers de journal que le mod tient précisément pour cela.

## Les quatre parties

Trois d'entre elles, vous seul pouvez les écrire. Rien dans le journal ne les dit.

1. **Ce que vous attendiez.** « Je m'attendais à pouvoir signer l'offre. »
2. **Ce qui s'est passé à la place.** « Le bouton n'a rien fait. »
3. **Quand, et à quelle fréquence.** L'heure permet de retrouver votre ligne en quelques secondes. Que cela arrive à chaque fois ou une seule fois décide de la façon dont on le poursuit.
4. **Les journaux.** Joints en tant que fichiers, pas en captures d'écran de fichiers.

Ensuite le contexte qui resserre : quelle carrière, votre version prise dans **Settings** (l'onglet des réglages) → **Updates** → **Current version:**, et si AMS2 était ouvert ou si vous étiez dans l'application seule. Si cela concerne une course, nommez la série, la manche, la classe et le circuit. Si cela concerne un baquet, nommez l'équipe.

La chose la plus utile que vous puissiez faire avant d'envoyer quoi que ce soit, c'est de reproduire la panne une fois, proprement : relancez l'application, faites la séquence la plus courte qui la déclenche, arrêtez-vous, copiez les journaux. Un fichier qui couvre une tentative vaut mieux qu'un fichier qui couvre toute une soirée.

## Les deux fichiers

**Settings** → **Support** contient une fiche, **Activity log** : *A single file with everything that happened: races, purchases, difficulty changes, app actions. If something goes wrong, share this file with your report.* Le bouton **View log** à côté ouvre `%LOCALAPPDATA%\ZeroToApex\logs` dans l'Explorateur.

Deux fichiers s'y trouvent, et il vous faut les deux.

| Fichier | Ce que c'est |
|---|---|
| `zta_support.log` | Votre session racontée en phrases : ce que vous avez ouvert, ce que le mod a fait, ce qui a échoué et pourquoi. Lisez celui-là vous-même avant d'écrire quoi que ce soit. |
| `zta_engine.log` | Le détail depuis l'intérieur d'AMS2. Bien plus long et bien plus technique. Joignez-le quand même, car un plantage s'explique ici et nulle part ailleurs. |

Les deux sont en texte brut, et les deux horodatent chaque ligne à la date et à l'heure, à la milliseconde près. C'est ainsi qu'une ligne de l'un se rattache à une ligne de l'autre, et au moment dont vous vous souvenez.

Aucun des deux ne grossit indéfiniment. Quand l'un devient très volumineux, le mod le repart à zéro au lancement suivant en écrivant une ligne qui le dit : copiez-les donc peu après le problème plutôt que trois sessions plus tard.

## Ce qui s'y trouve déjà, pour que vous n'ayez pas à le taper

- La version de l'application et la langue de l'interface, à la première ligne de la session.
- Chaque dossier que l'application a cherché au démarrage, chacun marqué trouvé ou manquant.
- Chaque écran que vous avez ouvert, dans l'ordre, et pour les offres, les négociations et les événements, l'identifiant de celui que vous regardiez.
- Chaque action envoyée par l'application au jeu et ce qui est revenu, refus compris, avec la raison écrite en toutes lettres. Un ordre qui n'a jamais atteint le jeu est consigné comme tel.
- Chaque course : votre position finale, la taille du plateau, la série, la classe et le circuit, et votre meilleur tour.
- Si chaque valeur de la préparation de course est bien passée dans le jeu, ou lesquelles ne sont pas passées.
- Chaque mouvement d'argent, avec ce qui l'a causé.
- Les changements de difficulté, une ligne par catégorie, y compris ce que la course d'étalonnage a mesuré et toute course que le mod a décidé de ne pas compter.
- Les photos de voitures, les cartes de circuits et les images de packs qui n'ont pas pu être chargées, avec le chemin exact qui a échoué.
- Les sauvegardes qui n'ont pas pu être écrites, et si votre sauvegarde précédente a survécu.
- Les plantages d'interface. L'écran **Something went wrong** écrit la panne dans le journal *avant* d'apparaître : elle est donc déjà enregistrée quand vous appuyez sur **Restart the app**.

Ce dernier point a un plafond. Après une série d'erreurs d'interface dans une même session, le journal cesse de les enregistrer et écrit une ligne qui le dit, et les erreurs identiques qui se suivent sont regroupées en une seule. Les deux mécanismes existent pour qu'un écran cassé ne puisse pas enterrer tout le reste, et tous deux sont une raison de relancer et de reproduire la panne une fois plutôt que de continuer à jouer une heure.

## Lisez le journal d'abord, car certaines pannes nomment leur propre solution

Il est écrit pour être lu par vous, pas seulement par nous.

Quand AMS2 jette notre grille et que vous vous retrouvez à courir contre des pilotes génériques, le journal le dit, liste les pilotes qu'il n'a pas reconnus, et donne la solution : retirer ou désactiver le pack de livrées, ou régénérer les grilles depuis **Settings** et relancer AMS2. Quand un circuit fait tourner une variante de kit aérodynamique d'une classe que le mod ne couvre pas encore, le journal dit que le pack de livrées n'y est *pas* pour quelque chose et vous demande de signaler le nom de classe, qu'il imprime. Quand un autre programme enveloppe le moteur de rendu du jeu et que la surcouche dans le jeu ne peut pas se dessiner, il nomme ce programme et le réglage à désactiver. Quand la préparation de course n'a pas pu être appliquée à temps, il dit quelles parties sont restées telles que le jeu les avait. Quand la mémoire partagée se tait pendant une course, il vous dit que la course ne peut pas être arbitrée et vous renvoie vers **Options** → **System** → **Shared Memory** = **"Project CARS 2"** dans AMS2.

Là où une ligne porte une solution, vous n'avez peut-être pas besoin de signaler du tout. Là où elle n'en porte pas, coller la ligne vaut mieux que la décrire.

## Après qu'AMS2 s'est fermé tout seul

Démarrez l'application et raccrochez-vous de nouveau. Le journal d'assistance ouvre la nouvelle session par une ligne indiquant que la session de jeu précédente s'est terminée par un plantage, et nomme le composant qui a fait tomber le jeu. Cette seule ligne suffit en général comme signalement.

Un fichier nommé `zta_crash_<date>_<heure>.dmp` peut aussi apparaître à côté des journaux. C'est un instantané du jeu au moment où il est mort, et seuls les trois plus récents sont conservés pour qu'ils ne puissent pas remplir votre disque. C'est un gros fichier : ne l'envoyez que si on vous le demande. C'est la ligne du journal qui est lue en premier.

## Ce qui est déjà connu

Signaler ces points à nouveau vous coûte du temps et ne nous apprend rien de neuf.

**Le nombre REP du coin supérieur droit.** Sous votre nom, l'application affiche l'étiquette **REP** suivie d'un nombre à quatre chiffres. Ce nombre est votre Rating, pas vos points de réputation. Ce sont deux choses différentes : le Rating est votre niveau sportif et fait toujours quatre chiffres, tandis que les points de réputation partent de zéro et restent petits longtemps. L'étiquette est au mauvais endroit et elle sera corrigée. D'ici là, lisez ce coin comme votre Rating, et lisez vos points de réputation dans **Market** (l'onglet du marché des pilotes), sous **REPUTATION**. [Glossaire](FR-Glossary) expose lequel est lequel et où chacun s'affiche.

**Safe mode: this AMS2 build is not supported; game actions are disabled.** et l'avis **AMS2 version not supported** sont le mod qui refuse de tourner contre une version d'AMS2 contre laquelle il n'a pas été vérifié. C'est un garde-fou, pas une panne. Ce qui vaut la peine d'être dit, c'est sur quelle version d'AMS2 vous êtes.

**Requires DLC** sur une série, et une manche verrouillée sur un circuit que vous ne possédez pas, sont du contenu que vous ne possédez pas plutôt qu'un défaut. Le journal nomme le pack.

[Limites connues](FR-Known-Limitations) porte le reste de la liste.

## Où l'envoyer

**Join the Discord** est le bouton en bas de la colonne de droite du **Hub** (l'onglet d'accueil), et sur la fenêtre Play tant que le jeu n'est pas raccroché. Il s'ouvre dans votre navigateur habituel.

Partager des données de course est autre chose. **Settings** → **Send race data** envoie la classe, le circuit, les réglages de lancement, le résultat et les temps au tour de chaque course afin d'affiner la difficulté de l'IA, et cela ne transporte jamais ni journal ni message. L'activer ne signale rien, et le désactiver ne vous empêche pas de signaler.

## Si quelque chose cloche

- **« View log a ouvert un dossier vide »** — l'application crée le dossier qu'on y ait écrit ou non. Si `zta_support.log` est là et que `zta_engine.log` ne l'est pas, c'est que le mod ne s'est jamais chargé dans AMS2. C'est cela qu'il faut signaler, et le premier fichier l'explique.
- **« L'application refuse de s'ouvrir, donc il n'y a pas de journal »** — le dossier contient encore la dernière session qui a tourné. Ses dernières lignes sont la meilleure preuve qui existe. Envoyez-les, en précisant qu'il s'agit de la session précédant celle qui a échoué.
- **« Le journal s'arrête au milieu de ma session »** — il cesse d'enregistrer les erreurs d'interface après une série, et écrit une ligne qui le dit. Relancez, reproduisez une fois, envoyez ce fichier plus court.
- **« Toute la soirée est dans le fichier et je ne sais pas ce qui compte »** — repérez-vous à l'heure. Chaque ligne en porte une, à la milliseconde près.
- **« Le fichier est trop gros pour être joint »** — compressez-le, ou réduisez-le aux minutes autour de la panne en précisant que vous l'avez coupé.
- **« Je ne veux pas que les chemins de mes dossiers soient publiés »** — les lignes de démarrage listent les chemins que l'application a vérifiés, et ceux-ci contiennent votre nom d'utilisateur Windows. Le nom de votre pilote s'y trouve aussi. Retirez-les avant de publier. Rien d'autre sur votre PC n'est enregistré.
- **« Je ne trouve pas mon numéro de version »** — **Settings** → **Updates**, la ligne **Current version:**.
- **« J'ai eu Something went wrong et j'ai relancé avant de copier quoi que ce soit »** — la panne a été écrite avant l'apparition de l'écran, et relancer n'efface pas le fichier. Elle est toujours là.
- **« Ma course n'a pas été arbitrée et je veux le signaler »** — cherchez d'abord la ligne sur la mémoire partagée. Si elle y est, la solution est dans les options d'AMS2, et cette course est perdue dans tous les cas.

## Voir aussi

- [Dépannage](FR-Troubleshooting)
- [Limites connues](FR-Known-Limitations)
- [Où vit votre sauvegarde](FR-Where-Your-Save-Lives)
- [**Settings**](FR-Settings)
- [Glossaire](FR-Glossary)
- [Versions et mises à jour](FR-Versions-And-Updates)
- [Dépannage de la VR](FR-VR-Troubleshooting)

---

[English](Reporting-A-Bug) · [Español](ES-Reporting-A-Bug) · [Português](PT-Reporting-A-Bug) · [Italiano](IT-Reporting-A-Bug) · [Deutsch](DE-Reporting-A-Bug) · **Français** · [Русский](RU-Reporting-A-Bug) · [한국어](KO-Reporting-A-Bug)

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
