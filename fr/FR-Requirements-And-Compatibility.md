# Configuration requise et compatibilité

Ce que Zero to Apex demande à votre PC, les versions d'Automobilista 2 contre lesquelles il est validé, et ce qu'il fait quand votre installation ne fait pas partie de celles qu'il connaît.

## Ce qu'il vous faut

| | |
|---|---|
| Windows 10 ou 11, 64 bits | L'application est un programme Windows. Il n'existe ni version Linux ni version macOS. |
| Automobilista 2 acheté et installé via Steam | Le bouton **Play** lance le jeu par Steam : Steam doit donc être installé et capable de démarrer AMS2. |
| Le jeu lancé au moins une fois | AMS2 ne crée son dossier utilisateur qu'à son premier démarrage, et c'est là que l'application lit vos réglages d'affichage. |
| Environ 10 Go libres sur le disque que Windows utilise pour ses fichiers temporaires, et environ 450 Mo conservés ensuite | Le premier démarrage fabrique les photos de voitures et les plans de circuits depuis votre propre installation. Les 10 Go sont temporaires et sont libérés automatiquement à la fin de l'étape. |
| Le .NET Runtime pour Windows 64 bits | Uniquement pour cette étape d'images. Sans lui, vous obtenez un message qui indique la page de téléchargement, et vous pouvez sauter l'étape et jouer avec des images provisoires. |

Deux réglages dans AMS2 doivent également être corrects : **Shared Memory** sur **Project CARS 2**, et la fenêtre sans bordure. [Réglages AMS2 obligatoires](FR-Required-AMS2-Settings) traite des deux ; l'assistant de premier démarrage vérifie celui de la fenêtre à votre place.

Tout ce que fait le mod est en solo. Il écrit votre course dans le **Custom Race** du jeu et en relit le résultat ; il n'a rien à voir avec les salons en ligne.

Vous n'avez pas besoin de compte. **Connect Patreon**, dans **Settings**, ne sert qu'aux fonctions réservées aux soutiens. Vous n'avez pas non plus besoin de tous les DLC : les séries dont vous ne possédez pas le contenu affichent **Requires DLC** et restent verrouillées, et le reste de la carrière continue sans elles.

## Trouver votre jeu

L'étape 2 de l'assistant de premier démarrage, **Finding Automobilista 2**, montre deux lignes : **Game installation** (l'installation du jeu) et **Game user folder** (le dossier utilisateur du jeu). Chacune se termine par un **Found** vert ou un **Not found** rouge, avec **Choose folder…** à côté. **Continue** reste grisé tant que les deux ne sont pas au vert.

La recherche ne connaît que les deux emplacements Steam standard sur C:. L'endroit où se trouve le *jeu* n'a aucune importance : une bibliothèque Steam sur un second disque est trouvée normalement, parce que l'application lit la liste de vos bibliothèques et la suit. Ce qui n'est pas trouvé automatiquement, c'est un client Steam que vous auriez déplacé ailleurs — **Game installation** ressort alors en **Not found** et vous désignez le dossier vous-même. Les deux lignes sont indépendantes : le dossier utilisateur est cherché dans vos Documents, il peut donc être au vert pendant que l'installation est au rouge.

Quand une ligne ressort en **Not found** au passage automatique, la ligne en dessous dit ce qu'elle cherchait : **Couldn't find AMS2AVX.exe there.** pour l'installation, et **Couldn't find graphicsconfigdx11.xml there. Run the game once, then retry.** pour le dossier utilisateur, c'est-à-dire « lancez le jeu une fois, puis réessayez ». Ce second cas correspond presque toujours à un jeu installé mais jamais ouvert. Si vous choisissez ensuite un dossier à la main et que ce n'est pas le bon, la ligne affiche le chemin que vous avez désigné et reste rouge.

## Votre écran

AMS2 doit tourner en fenêtre sans bordure. L'assistant dit pourquoi à l'étape **Display requirement** : **The app covers the game window in management mode, so AMS2 must run in borderless.** Il lit votre réglage et affiche soit **Borderless is enabled.**, soit **AMS2 is not in borderless mode.**, et **Continue** ne s'allume que lorsqu'il lit le premier.

**Fix it for me** fait le changement à votre place et garde à côté une copie de la configuration d'affichage d'origine. Il exige que le jeu soit fermé : avec AMS2 ouvert vous obtenez **Close AMS2 first so I can edit the display config.** et le bouton est désactivé. Si vous préférez faire le changement dans AMS2, faites-le là-bas puis appuyez sur **Re-check**.

C'est cette étape qui bloque le plus souvent une configuration en triple écran, parce que ces installations restent couramment dans un mode plein écran et que l'étape ne passe au vert que si elle lit « sans bordure ».

Pour le reste, résolution et format d'image sont libres. Triple écran, ultra-large et formats inhabituels sont gérés : quand le mod parcourt les menus du jeu pour préparer votre course, il mesure la bande dans laquelle le jeu dessine réellement son menu au lieu de supposer que le menu remplit l'écran. Un bureau très large où AMS2 centre le menu avec des bandes noires sur les côtés fonctionne donc comme un simple 16:9.

L'application, elle, est une fenêtre ordinaire sur l'un de vos écrans. Elle se souvient de l'endroit où vous l'avez mise — position, taille, écran et état agrandi ou non — et rouvre là la fois suivante ; si cet écran n'est plus branché, elle s'ouvre sur un écran qui l'est. En mode gestion, elle passe en plein écran sur l'écran où elle se trouve, et le bouton ❐ en haut à droite la remet en fenêtre. Ce choix est mémorisé : l'application revient à celui des deux que vous avez retenu en dernier.

## Quelles versions d'AMS2 fonctionnent

Chaque version du mod est validée contre des versions précises du jeu, actuellement 1.6.9.9 et 1.6.9.91. La liste qui fait foi est celle qu'affiche l'application, pas une liste écrite ailleurs.

Quand vous appuyez sur **Play** avec une version qui n'y figure pas, l'application s'arrête avant de lancer quoi que ce soit et affiche un panneau ambre, **AMS2 version not supported**, qui nomme la version lue dans votre jeu et celles que cette version du mod prend en charge. Vous avez deux sorties. **Check for a mod update** cherche une version plus récente de Zero to Apex, et devient **Install now** s'il y en a une. **Continue anyway (at your own risk)** joue quand même, et le panneau dit ce que vous acceptez : tourner sur une version non validée peut faire planter le jeu.

Si la version ne peut pas être lue du tout, vous n'êtes pas bloqué et le jeu se lance normalement.

Un second cas, plus discret : le jeu démarre et la liaison se fait, mais le mod n'arrive pas à s'accrocher à cette version. Le **Hub** affiche alors, en ambre, **Safe mode: this AMS2 build is not supported; game actions are disabled.** Vous pouvez parcourir votre carrière, mais rien de ce qui touche au jeu ne fonctionnera tant que le mod n'aura pas rattrapé son retard.

## Pilotes graphiques et surcouches

Si un autre programme insère sa propre couche entre AMS2 et votre écran, le panneau du mod dans le jeu peut se retrouver sans endroit où se dessiner : les courses sont bien préparées, mais vous ne voyez rien se passer dans le jeu.

Le mod détecte cet enveloppement au démarrage du jeu et écrit une ligne dans le journal d'assistance, en nommant le programme responsable. Quand il reconnaît NVIDIA Smooth Motion, la ligne porte la solution : NVIDIA App > Graphics > Automobilista 2 > Smooth Motion sur off, puis relancer le jeu. Pour tout le reste, il vous demande de fermer vos outils de capture et de surcouche, ou de désactiver leur accroche DirectX pour AMS2, et de relancer le jeu. Le journal se lit depuis **Settings**, **Support**, **View log**.

## Mémoire

Certaines machines se figent longuement quand vous appuyez sur **Race**, avec la mémoire utilisée par le jeu qui grimpe pendant qu'il ne se passe rien. L'interrupteur est en bas à gauche de l'écran **Play** : **Low RAM (experimental)**. Son infobulle énonce le compromis : il empêche le mod de faire une recherche lourde dans toute la mémoire pendant que la course charge. Il s'applique au lancement suivant du jeu.

## Cohabiter avec d'autres mods

Pour entrer dans le jeu, le mod pose un fichier nommé `dinput8.dll` dans votre dossier AMS2 avant le lancement, et le jeu le charge au démarrage. Trois conséquences méritent d'être connues.

Le fichier est retiré quand vous fermez l'application — si AMS2 est encore ouvert, l'application attend un moment que le jeu se ferme, parce que Windows refuse de supprimer un fichier chargé par le jeu — et s'il n'a pas pu être retiré à ce moment-là, il est nettoyé au démarrage suivant de l'application. Donc AMS2 lancé directement depuis Steam, avec Zero to Apex fermé, c'est votre jeu d'origine sans aucun mod.

Si vous aviez déjà un fichier de ce nom venant d'un autre mod, il est mis de côté et jamais écrasé, et il revient à sa place quand le nôtre est retiré. Tant que le nôtre est en place, en revanche, c'est cet autre mod qui ne se charge pas. Tout ce qui s'accroche au jeu d'une autre manière n'est pas affecté, et les entrées du volant et des pédales passent directement, sans être touchées.

Windows ne lit ce fichier qu'au démarrage du jeu. C'est pour cela que si vous lancez AMS2 vous-même puis ouvrez l'application, vous obtenez **AMS2 is running but not linked to the app.** et que le bouton principal devient **Restart AMS2**. Un premier appui ne ferme rien : il s'explique avec **AMS2 is already open. Windows only reads the overlay file when the game starts, so it has to be restarted. Any race in progress will be lost.** et attend un second appui sur **Yes, close and restart**.

Le reste de votre installation est laissé tranquille. Le mod écrit ses grilles d'IA dans le dossier des pilotes IA du jeu, en sauvegardant tout fichier que vous y aviez déjà. **Restore originals** vous les rend et supprime ce que le mod a écrit. Le bouton est en bas à gauche de l'écran **Play**, à côté du numéro de version, et demande deux appuis : le second affiche **Confirm restore**. Il ne fonctionne qu'avec le jeu fermé — sinon vous obtenez **Close Automobilista 2 first — its files are in use while the game runs.** Le mod réécrira ses grilles au prochain appui sur **Play**.

Les livrées réelles optionnelles sont installées dans le dossier `Overrides` du jeu, exactement là où va une installation manuelle de skin.

## Antivirus

Les logiciels de sécurité s'intéressent parfois au fichier ci-dessus, ou à l'application elle-même. S'il est mis en quarantaine, **Play** échoue avec le panneau **AMS2 bridge could not start** et une ligne qui nomme ce qui manque, suivie de trois étapes : consulter l'historique de protection de la Sécurité Windows pour y trouver un fichier Zero to Apex mis en quarantaine, réinstaller uniquement depuis la version officielle en vérifiant son SHA-256 publié, et soumettre le fichier à votre éditeur de sécurité comme faux positif s'il a été bloqué. L'étape de génération des images peut être touchée de la même façon, et elle le dit : **The extraction tool that ships with the app (PCarsTools.exe) is damaged, so it cannot start.**

## Linux, Proton et le Steam Deck

Non pris en charge. La seule chose publiée est un installateur Windows, et la seule configuration testée est Windows 10 ou 11 en 64 bits. Un Steam Deck fait tourner la même pile Linux et reçoit la même réponse.

Proton exécute des programmes Windows, alors la question revient sans cesse. Le hic, c'est que Zero to Apex ne tourne pas simplement à côté de votre jeu. Il lit votre bibliothèque Steam, pose un fichier dans le dossier du jeu, lance le jeu via Steam, s'accroche à lui pendant qu'il tourne, et lit et écrit dans le dossier utilisateur du jeu tout du long. Chacune de ces opérations franchit la frontière entre l'application et le jeu, et à l'intérieur d'une couche de compatibilité, les deux sont des mondes séparés tant que personne ne les fait partager le même. Rien dans l'application ne cherche à organiser cela, et aucune de ses parties n'y est testée. Si vous parvenez à en faire fonctionner une partie, nous ne pourrons pas vous aider sur celles qui résistent.

## VR

La VR est prise en charge et a ses propres pages. En résumé : la ligne de l'écran **Play** bascule entre **Flat** (écran plat) et **VR**, et sous **VR** le choix du runtime est **SteamVR**, **Oculus VR** ou **Choose in Steam** pour tout ce qui a besoin du sélecteur de lancement de Steam. Le panneau flottant dans le casque fonctionne sous SteamVR et sous Oculus. Avec OpenComposite comme runtime actif, ce panneau ne démarre pas : le jeu tourne toujours en VR, l'application reste sur votre écran, et le journal d'assistance en consigne la raison.

## Si quelque chose cloche

- **« Il dit Not found alors que mon jeu est bien là, sur mon disque D: »** — le disque n'est pas le problème. L'application trouve n'importe quelle bibliothèque Steam ; ce qu'elle ne cherche qu'à l'endroit standard, c'est le client Steam lui-même. Utilisez **Choose folder…** sur la ligne **Game installation** et désignez le dossier qui contient AMS2AVX.exe.
- **« Continue est grisé et je n'arrive pas à passer l'assistant »** — l'une des deux lignes de l'étape de détection n'est pas au vert, ou l'étape d'affichage n'a pas encore lu « sans bordure ». Les deux verrous sont sur l'étape que vous avez sous les yeux.
- **« Avec trois écrans, ça ne démarre pas »** — le triple écran est pris en charge. Regardez d'abord l'étape **Display requirement** : ces installations restent souvent dans un mode plein écran, et l'assistant ne continue pas tant qu'il ne lit pas **Borderless is enabled.** Vérifiez ensuite si la fenêtre de l'application ne s'est pas ouverte sur un écran que vous ne regardez pas ; elle rouvre là où vous l'aviez laissée.
- **« AMS2 didn't start in time. »** — l'application attend deux minutes que le jeu apparaisse. Steam qui se met à jour, une reconstruction de shaders ou un disque lent peuvent dépasser ce délai. Appuyez de nouveau sur **Play** une fois le jeu lancé.
- **« Le panneau ambre dit que ma version d'AMS2 n'est pas prise en charge »** — votre jeu a été mis à jour avant le mod. Utilisez d'abord **Check for a mod update**. **Continue anyway (at your own risk)** est là si vous acceptez le risque de plantage.
- **« Le Hub dit Safe mode et rien de ce qui touche au jeu ne marche »** — le mod est raccroché mais n'arrive pas à s'accrocher à cette version d'AMS2. Même cause, même solution : mettez le mod à jour.
- **« La génération a échoué et le message parle de .NET »** — l'outil qui lit les fichiers du jeu a besoin du .NET Runtime 64 bits. Installez-le et appuyez sur **Retry**, ou appuyez sur **Continue** et générez les images plus tard depuis **Settings**.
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

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
