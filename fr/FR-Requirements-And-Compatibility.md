# Configuration requise et compatibilité

Ce que Zero to Apex demande à votre PC, les versions d'Automobilista 2 contre lesquelles il est validé, et ce qu'il fait quand votre installation ne fait pas partie de celles qu'il connaît.

## Ce qu'il vous faut

| | |
|---|---|
| Windows 10 ou 11, 64 bits | L'application est un programme Windows. Il n'existe ni version Linux ni version macOS. |
| Automobilista 2 acheté et installé via Steam | Le bouton **Jouer** lance le jeu par Steam : Steam doit donc être installé et capable de démarrer AMS2. |
| Le jeu lancé au moins une fois | AMS2 ne crée son dossier utilisateur qu'à son premier démarrage, et c'est là que l'application lit vos réglages d'affichage. |
| Environ 10 Go libres sur le disque que Windows utilise pour ses fichiers temporaires, et environ 450 Mo conservés ensuite | Le premier démarrage fabrique les photos de voitures et les plans de circuits depuis votre propre installation. Les 10 Go sont temporaires et sont libérés automatiquement à la fin de l'étape. |
| Le .NET Runtime pour Windows 64 bits | Uniquement pour cette étape d'images. Sans lui, vous obtenez un message qui indique la page de téléchargement, et vous pouvez sauter l'étape et jouer avec des images provisoires. |

Sur Steam, votre jeu doit être en AMS2 1.7.0 (voir ci-dessous). Deux réglages dans AMS2 doivent aussi être bons : **Shared Memory** sur **Project CARS 2**, et le mode sans bordure. [Réglages AMS2 obligatoires](FR-Required-AMS2-Settings) traite des deux ; l'assistant du premier lancement vérifie celui sans bordure pour vous.

Tout ce que fait le mod est en solo. Il écrit votre course dans le **Custom Race** du jeu et en relit le résultat ; il n'a rien à voir avec les salons en ligne.

Vous n'avez pas besoin de compte. **Connecter Patreon**, dans **Réglages**, ne sert qu'aux fonctions réservées aux soutiens. Vous n'avez pas non plus besoin de tous les DLC : les séries dont vous ne possédez pas le contenu affichent **Nécessite DLC** et restent verrouillées, et le reste de la carrière continue sans elles.

## Trouver votre jeu

L'étape 2 de l'assistant de premier démarrage, **Recherche d'Automobilista 2**, montre deux lignes : **Installation du jeu** et **Dossier utilisateur AMS2**. Chacune se termine par un **Trouvé** vert ou un **Introuvable** rouge, avec **Choisir un dossier…** à côté. **Continuer** reste grisé tant que les deux ne sont pas au vert.

La recherche ne connaît que les deux emplacements Steam standard sur C:. L'endroit où se trouve le *jeu* n'a aucune importance : une bibliothèque Steam sur un second disque est trouvée normalement, parce que l'application lit la liste de vos bibliothèques et la suit. Ce qui n'est pas trouvé automatiquement, c'est un client Steam que vous auriez déplacé ailleurs — **Installation du jeu** ressort alors en **Introuvable** et vous désignez le dossier vous-même. Les deux lignes sont indépendantes : le dossier utilisateur est cherché dans vos Documents, il peut donc être au vert pendant que l'installation est au rouge.

Quand une ligne ressort en **Introuvable** au passage automatique, la ligne en dessous dit ce qu'elle cherchait : **Impossible de trouver AMS2AVX.exe ici.** pour l'installation, et **Impossible de trouver graphicsconfigdx11.xml ici. Lance le jeu une fois, puis réessaie.** pour le dossier utilisateur, c'est-à-dire « lancez le jeu une fois, puis réessayez ». Ce second cas correspond presque toujours à un jeu installé mais jamais ouvert. Si vous choisissez ensuite un dossier à la main et que ce n'est pas le bon, la ligne affiche le chemin que vous avez désigné et reste rouge.

## Votre écran

AMS2 doit tourner en fenêtre sans bordure. L'assistant dit pourquoi à l'étape **Exigence d'affichage** : **L'app recouvre la fenêtre du jeu en mode gestion, donc AMS2 doit tourner sans bordure.** Il lit votre réglage et affiche soit **Le mode sans bordure est activé.**, soit **AMS2 n'est pas en mode sans bordure.**, et **Continuer** ne s'allume que lorsqu'il lit le premier.

**Corrige-le pour moi** fait le changement à votre place et garde à côté une copie de la configuration d'affichage d'origine. Il exige que le jeu soit fermé : avec AMS2 ouvert vous obtenez **Ferme AMS2 d'abord pour que je puisse modifier la config d'affichage.** et le bouton est désactivé. Si vous préférez faire le changement dans AMS2, faites-le là-bas puis appuyez sur **Revérifier**.

C'est cette étape qui bloque le plus souvent une configuration en triple écran, parce que ces installations restent couramment dans un mode plein écran et que l'étape ne passe au vert que si elle lit « sans bordure ».

Pour le reste, résolution et format d'image sont libres. Triple écran, ultra-large et formats inhabituels sont gérés : quand le mod parcourt les menus du jeu pour préparer votre course, il mesure la bande dans laquelle le jeu dessine réellement son menu au lieu de supposer que le menu remplit l'écran. Un bureau très large où AMS2 centre le menu avec des bandes noires sur les côtés fonctionne donc comme un simple 16:9.

L'application, elle, est une fenêtre ordinaire sur l'un de vos écrans. Elle se souvient de l'endroit où vous l'avez mise — position, taille, écran et état agrandi ou non — et rouvre là la fois suivante ; si cet écran n'est plus branché, elle s'ouvre sur un écran qui l'est. En mode gestion, elle passe en plein écran sur l'écran où elle se trouve, et le bouton ❐ en haut à droite la remet en fenêtre. Ce choix est mémorisé : l'application revient à celui des deux que vous avez retenu en dernier.

## Quelles versions d'AMS2 fonctionnent

Chaque version du mod est validée contre des builds précis du jeu. Zero to Apex 0.8.3 nécessite **Automobilista 2 V1.7.0** : builds 1.7.0.24 et 1.7.0.25. Si vous restez sur la branche `previousbuild` dans Steam, gardez Zero to Apex 0.8.2. La liste qui fait foi est celle affichée dans l'app.

Quand vous appuyez sur **Jouer** avec une version qui n'y figure pas, l'application s'arrête avant de lancer quoi que ce soit et affiche un panneau ambre, **Version d'AMS2 non prise en charge**, qui nomme la version lue dans votre jeu et celles que cette version du mod prend en charge. Vous avez deux sorties. **Chercher une mise à jour du mod** cherche une version plus récente de Zero to Apex, et devient **Installer maintenant** s'il y en a une. **Continuer quand même (à tes risques)** joue quand même, et le panneau dit ce que vous acceptez : tourner sur une version non validée peut faire planter le jeu.

Si la version ne peut pas être lue du tout, vous n'êtes pas bloqué et le jeu se lance normalement.

Un second cas, plus discret : le jeu démarre et la liaison se fait, mais le mod n'arrive pas à s'accrocher à cette version. L'**Accueil** affiche alors, en ambre, **Mode sans échec : cette version d'AMS2 n'est pas prise en charge ; actions de jeu désactivées.** Vous pouvez parcourir votre carrière, mais rien de ce qui touche au jeu ne fonctionnera tant que le mod n'aura pas rattrapé son retard.

## Pilotes graphiques et surcouches

Si un autre programme insère sa propre couche entre AMS2 et votre écran, le panneau du mod dans le jeu peut se retrouver sans endroit où se dessiner : les courses sont bien préparées, mais vous ne voyez rien se passer dans le jeu.

Le mod détecte cet enveloppement au démarrage du jeu et écrit une ligne dans le journal d'assistance, en nommant le programme responsable. Quand il reconnaît NVIDIA Smooth Motion, la ligne porte la solution : NVIDIA App > Graphics > Automobilista 2 > Smooth Motion sur off, puis relancer le jeu. Pour tout le reste, il vous demande de fermer vos outils de capture et de surcouche, ou de désactiver leur accroche DirectX pour AMS2, et de relancer le jeu. Le journal se lit depuis **Réglages**, **Support**, **Voir le journal**.

## Mémoire

Certaines machines se figent longuement quand vous appuyez sur **Course**, avec la mémoire utilisée par le jeu qui grimpe pendant qu'il ne se passe rien. L'interrupteur est en bas à gauche de l'écran **Jouer** : **RAM faible (expérimental)**. Son infobulle énonce le compromis : il empêche le mod de faire une recherche lourde dans toute la mémoire pendant que la course charge. Il s'applique au lancement suivant du jeu.

## Cohabiter avec d'autres mods

Pour entrer dans le jeu, le mod pose un fichier nommé `dinput8.dll` dans votre dossier AMS2 avant le lancement, et le jeu le charge au démarrage. Trois conséquences méritent d'être connues.

Le fichier est retiré quand vous fermez l'application — si AMS2 est encore ouvert, l'application attend un moment que le jeu se ferme, parce que Windows refuse de supprimer un fichier chargé par le jeu — et s'il n'a pas pu être retiré à ce moment-là, il est nettoyé au démarrage suivant de l'application. Donc AMS2 lancé directement depuis Steam, avec Zero to Apex fermé, c'est votre jeu d'origine sans aucun mod.

Si un autre programme avait placé son propre `dinput8.dll` dans votre dossier AMS2 (les outils de volant et de retour de force le font), il est mis de côté, jamais écrasé, et revient quand le nôtre est retiré. Tant que le nôtre est en place, le mod fait tout passer par le fichier de ce programme, qui continue donc de fonctionner.

Windows ne lit ce fichier qu'au démarrage du jeu. C'est pour cela que si vous lancez AMS2 vous-même puis ouvrez l'application, vous obtenez **AMS2 is running but not linked to the app.** et que le bouton principal devient **Redémarrer AMS2**. Un premier appui ne ferme rien : il s'explique avec **AMS2 est déjà ouvert. Windows ne lit le fichier de l'overlay qu'au démarrage du jeu, donc il faut le redémarrer. Toute course en cours sera perdue.** et attend un second appui sur **Oui, fermer et redémarrer**.

Le reste de votre installation est laissé tranquille. Le mod écrit ses grilles d'IA dans le dossier des pilotes IA du jeu, en sauvegardant tout fichier que vous y aviez déjà. **Restaurer les originaux** vous les rend et supprime ce que le mod a écrit. Le bouton est en bas à gauche de l'écran **Jouer**, à côté du numéro de version, et demande deux appuis : le second affiche **Confirmer restauration**. Il ne fonctionne qu'avec le jeu fermé — sinon vous obtenez **Ferme Automobilista 2 d'abord — ses fichiers sont utilisés tant que le jeu tourne.** Le mod réécrira ses grilles au prochain appui sur **Jouer**.

Les livrées réelles optionnelles sont installées dans le dossier `Overrides` du jeu, exactement là où va une installation manuelle de skin.

## Antivirus

Les logiciels de sécurité s'intéressent parfois au fichier ci-dessus, ou à l'application elle-même. S'il est mis en quarantaine, **Jouer** échoue avec le panneau **Le pont AMS2 n'a pas pu démarrer** et une ligne qui nomme ce qui manque, suivie de trois étapes : consulter l'historique de protection de la Sécurité Windows pour y trouver un fichier Zero to Apex mis en quarantaine, réinstaller uniquement depuis la version officielle en vérifiant son SHA-256 publié, et soumettre le fichier à votre éditeur de sécurité comme faux positif s'il a été bloqué. L'étape de génération des images peut être touchée de la même façon, et elle le dit : **The extraction tool that ships with the app (PCarsTools.exe) is damaged, so it cannot start.**

## Linux, Proton et le Steam Deck

Non pris en charge. La seule chose publiée est un installateur Windows, et la seule configuration testée est Windows 10 ou 11 en 64 bits. Un Steam Deck fait tourner la même pile Linux et reçoit la même réponse.

Proton exécute des programmes Windows, alors la question revient sans cesse. Le hic, c'est que Zero to Apex ne tourne pas simplement à côté de votre jeu. Il lit votre bibliothèque Steam, pose un fichier dans le dossier du jeu, lance le jeu via Steam, s'accroche à lui pendant qu'il tourne, et lit et écrit dans le dossier utilisateur du jeu tout du long. Chacune de ces opérations franchit la frontière entre l'application et le jeu, et à l'intérieur d'une couche de compatibilité, les deux sont des mondes séparés tant que personne ne les fait partager le même. Rien dans l'application ne cherche à organiser cela, et aucune de ses parties n'y est testée. Si vous parvenez à en faire fonctionner une partie, nous ne pourrons pas vous aider sur celles qui résistent.

## VR

La VR est prise en charge et a ses propres pages. En bref : la ligne de l'écran **Jouer** bascule entre **Écran plat** et **VR**, et sous **VR** le choix du runtime est **SteamVR**, **Oculus VR** ou **Choisir dans Steam** pour tout ce qui a besoin du sélecteur de lancement de Steam. Le panneau flottant dans le casque fonctionne sur SteamVR et sur Oculus. OpenComposite (avec VDXR, PimaxXR, WMR ou l'OpenXR de Meta) est détecté tout seul, et le panneau s'affiche aussi dans le casque.

## Si quelque chose cloche

- **« Il affiche Introuvable et mon jeu est bien là sur mon disque D: »** - le disque n'est pas le problème. L'app trouve n'importe quelle bibliothèque Steam ; elle ne cherche à l'emplacement standard que le client Steam lui-même. Utilisez **Choisir un dossier…** sur la ligne **Installation du jeu** et pointez le dossier contenant AMS2AVX.exe ou AMS2.exe.
- **« Continue est grisé et je n'arrive pas à passer l'assistant »** — l'une des deux lignes de l'étape de détection n'est pas au vert, ou l'étape d'affichage n'a pas encore lu « sans bordure ». Les deux verrous sont sur l'étape que vous avez sous les yeux.
- **« Avec trois écrans, ça ne démarre pas »** — le triple écran est pris en charge. Regardez d'abord l'étape **Exigence d'affichage** : ces installations restent souvent dans un mode plein écran, et l'assistant ne continue pas tant qu'il ne lit pas **Le mode sans bordure est activé.** Vérifiez ensuite si la fenêtre de l'application ne s'est pas ouverte sur un écran que vous ne regardez pas ; elle rouvre là où vous l'aviez laissée.
- **« AMS2 didn't start in time. »** — l'application attend deux minutes que le jeu apparaisse. Steam qui se met à jour, une reconstruction de shaders ou un disque lent peuvent dépasser ce délai. Appuyez de nouveau sur **Jouer** une fois le jeu lancé.
- **« Le panneau orange dit que ma version d'AMS2 n'est pas prise en charge »** - votre jeu n'est pas en 1.7.0, ou il a été mis à jour avant le mod. Vérifiez la version qu'il nomme, puis **Chercher une mise à jour du mod**. **Continuer quand même (à tes risques)** est là si vous acceptez le risque de plantage.
- **« Le Hub dit Safe mode et rien de ce qui touche au jeu ne marche »** — le mod est raccroché mais n'arrive pas à s'accrocher à cette version d'AMS2. Même cause, même solution : mettez le mod à jour.
- **« La génération a échoué et le message parle de .NET »** — l'outil qui lit les fichiers du jeu a besoin du .NET Runtime 64 bits. Installez-le et appuyez sur **Réessayer**, ou appuyez sur **Continuer** et générez les images plus tard depuis **Réglages**.
- **« Not enough temporary disk space (~10 GB needed during generation). »** — l'espace est nécessaire sur le disque où Windows garde ses fichiers temporaires, en général celui où Windows lui-même est installé, pas celui qui héberge le jeu.
- **« AMS2 tourne mais je ne vois jamais l'écran du mod dans le jeu »** — quelque chose enveloppe probablement le moteur de rendu. Lisez d'abord le journal d'assistance : il nomme le programme. NVIDIA Smooth Motion et les surcharges de la NVIDIA App pour Automobilista 2 sont le cas courant ; les outils de capture et de surcouche sont l'autre. Désactivez le coupable et relancez le jeu.
- **« J'ai lancé AMS2 depuis Steam et l'application refuse de s'y raccrocher »** — le jeu ne lit le fichier du mod qu'à son démarrage, il faut donc le relancer. Le bouton propose exactement cela.

## Voir aussi

- [Installation](FR-Installing)
- [Se raccrocher à AMS2](FR-Linking-With-AMS2)
- [Réglages AMS2 obligatoires](FR-Required-AMS2-Settings)
- [Mise à jour et désinstallation](FR-Updating-And-Uninstalling)
- [Jouer en VR](FR-Playing-In-VR)
- [Les DLC et le contenu manquant](FR-DLC-And-Missing-Content)
- [Où vit votre sauvegarde](FR-Where-Your-Save-Lives)
- [Versions et mises à jour](FR-Versions-And-Updates)
- [Dépannage](FR-Troubleshooting)
- [Limites connues](FR-Known-Limitations)

---

[English](Requirements-And-Compatibility) · [Español](ES-Requirements-And-Compatibility) · [Português](PT-Requirements-And-Compatibility) · [Italiano](IT-Requirements-And-Compatibility) · [Deutsch](DE-Requirements-And-Compatibility) · **Français** · [Русский](RU-Requirements-And-Compatibility) · [한국어](KO-Requirements-And-Compatibility)

_Zero to Apex 0.8.3 - page reviewed 2026-12-22._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
