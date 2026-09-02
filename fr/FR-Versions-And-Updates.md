# Versions et mises à jour

Ce que veut dire le numéro de version affiché dans le coin, comment une version plus récente arrive sur votre PC, et à quoi elle touche en arrivant.

## Deux numéros de version qui n'ont aucun rapport

**Zero to Apex** a le sien, et il se lit comme `0.6.5`. L'écran **Play** l'imprime dans le coin inférieur gauche avec un `v` devant, et **Settings** (l'onglet des réglages) → **Updates** imprime la même chose sous **Current version:**. C'est ce numéro-là qu'un signalement de bug réclame.

**Automobilista 2** en a un aussi, et il appartient au jeu. Chaque version du mod est validée contre des versions précises du jeu, et l'application les nomme quand il le faut : appuyez sur **Play** sur une version qui n'est pas dans cette liste et vous obtenez le panneau ambre **AMS2 version not supported**, avec la version lue dans votre jeu et celles que cette version du mod prend en charge. Ce panneau ne dit pas que votre installation du mod est cassée — en général, le jeu a été mis à jour et le mod n'a pas encore suivi. [Configuration requise et compatibilité](FR-Requirements-And-Compatibility) explique quoi faire.

## Comment une nouvelle version vous parvient

L'application interroge d'elle-même, une fois, à chaque ouverture, et vous voyez la réponse à deux endroits.

L'écran **Play** l'imprime sur la ligne en bas à gauche, juste après la version : **You are up to date**, ou **Version 0.6.5 available**, ou la raison de l'échec de la vérification.

S'il y a du nouveau, un panneau intitulé **Update available** apparaît aussi par-dessus ce que vous regardiez, avec le numéro de version, un résumé des changements, **Install now** et **Later**. **Later** le range jusqu'à la prochaine ouverture de l'application, donc il revient ; ce n'est pas un refus définitif. Le panneau n'apparaît jamais par-dessus une course déjà lancée, ni par-dessus l'écran **AMS2 version not supported** — celui-ci porte son propre bouton **Check for a mod update**, qui devient **Install now** quand il trouve quelque chose.

Vous pouvez aussi demander à tout moment, depuis **Settings** → **Updates** → **Check for updates**. Dans les deux cas, la réponse tient en une ligne.

| Ligne | Ce qui se passe |
|---|---|
| **Checking…** | La demande est en cours. Le bouton est désactivé pendant ce temps. |
| **You are up to date** | Rien de plus récent n'est publié. |
| **Version 0.6.5 available** | Il y a du nouveau. Le bouton devient **Install now**. |
| **Downloading… 47%** | **Install now** a été pressé. Le pourcentage est celui du téléchargement. |
| **Restarting to apply the update…** | Le téléchargement est terminé et l'application se ferme pour revenir sur la nouvelle version. |
| **Update error:** suivi d'une raison | La vérification ou le téléchargement a échoué. |

**Install now** fait tout le travail : télécharger, installer, redémarrer l'application pour vous. Les mises à jour ne viennent jamais que de la page officielle des versions, et l'application n'installe qu'une version portant la signature du mod.

Une vérification qui échoue ne vous coûte rien et n'installe rien — vous restez sur la version que vous aviez. Au démarrage, elle est aussi discrète : sans connexion, il n'y a tout simplement pas de panneau, et la raison apparaît sur la ligne de l'écran **Play** et dans **Settings** → **Updates**. Appuyez de nouveau sur **Check for updates** plus tard, ou récupérez la version à la main.

Fermez Automobilista 2 avant d'installer. La mise à jour laisse le jeu tranquille et ne le ferme pas pour vous, mais l'application redémarre pour terminer, et un jeu déjà lancé garde la version avec laquelle il a démarré. L'application le formule ainsi quand vous tentez de vous raccrocher à un jeu déjà ouvert : *AMS2 is already open. Windows only reads the overlay file when the game starts, so it has to be restarted. Any race in progress will be lost.*

## Lire ce qui a changé avant d'installer

Quand une mise à jour attend, un bloc **What's new** se place sous la ligne de version — dans le panneau de démarrage comme dans **Settings** → **Updates**, avec le même texte des deux côtés.

C'est un titre par changement, avec leur nombre indiqué à côté sous la forme **N changes**, regroupés sous les intitulés qu'emploient les notes de version : **Fixed**, **Added** et ainsi de suite. Ces intitulés restent en anglais même avec l'application réglée en espagnol, parce qu'ils sont recopiés directement des notes. La liste défile toute seule quand elle est longue.

**Show the detail** ouvre le paragraphe qui se cache derrière chaque titre, et **Headlines only** les replie. Le guide d'installation que la page des versions ajoute à la fin n'est pas un changement et n'est pas compté comme tel.

Quand les notes d'une version ne sont pas écrites dans cette forme, aucune liste n'est dessinée et le panneau se résume au numéro de version et aux boutons. Rien n'est cassé ; il n'y a simplement rien à résumer.

## Ce qu'une mise à jour fait à votre carrière

Rien. Vos carrières vivent dans `%LOCALAPPDATA%\ZeroToApex\saves`, et installer une version ne touche pas à ce dossier. Une carrière écrite par une version plus ancienne est mise à jour au chargement, en conservant sa difficulté par catégorie, son mode météo, son réglage de drapeau jaune et ses contrats, et elle reste dans le même emplacement avec le même argent, le même classement et le même journal de course. La désinstallation est la seule chose qui puisse supprimer une carrière, et seulement si vous cochez la case qui le dit. [Où vit votre sauvegarde](FR-Where-Your-Save-Lives) détaille le dossier, et copier `saves\profiles\` ailleurs est la sauvegarde si vous en voulez une malgré tout.

Ce qu'une mise à jour remplace, ce sont les données propres au mod : calendriers, séries, échelle des catégories, liste des livrées recommandées. Cela arrive au premier démarrage de l'application après l'installation — c'est-à-dire le redémarrage que l'installateur fait déjà pour vous, si bien qu'au moment où vous regardez de nouveau l'application, c'est fait. Relancez également Automobilista 2 avant votre prochaine course, car le jeu lit les grilles une fois, à son démarrage.

## Après une mise à jour du jeu, plutôt que du mod

Deux choses valent la peine d'être faites.

Les nouvelles voitures et les nouveaux circuits arrivent sans photos tant que vous n'avez pas lancé **Settings** → **Game assets** → **Regenerate**, qui explique ce qu'il va faire : *Regenerate after an AMS2 update to pick up new cars and tracks. Existing images are kept; only missing ones are created.*

Et si le mod ne prend pas encore en charge la nouvelle version du jeu, c'est le panneau ambre **AMS2 version not supported** que vous rencontrez à **Play**. **Check for a mod update** est la première chose à essayer ; **Continue anyway (at your own risk)** est la seconde, et elle dit ce qu'elle veut dire.

## Des étiquettes fausses dans cette version

Certaines choses à l'écran sont connues pour être fausses et attendent une version future. Elles sont écrites ici pour que vous ne passiez pas une soirée à vous demander si l'erreur vient de vous.

L'étiquette **REP** dans le coin supérieur droit, sous votre nom, affiche un nombre à quatre chiffres. **Ce nombre est votre Rating, pas vos points de réputation.** L'étiquette est au mauvais endroit et elle sera corrigée. D'ici là, lisez ce coin comme votre Rating : votre niveau sportif, ce à quoi les baquets et votre rang mondial vous mesurent. Vos points de réputation sont le nombre à deux ou trois chiffres affiché dans **Market** (l'onglet du marché des pilotes), sous le titre **REPUTATION**. Après une course, **Results** montre les deux côte à côte, une carte **ELO** et une carte **REP**, ce qui est la façon la plus rapide de voir qu'il s'agit de deux nombres distincts. [Glossaire](FR-Glossary) expose ce qui fait bouger chacun.

[Limites connues](FR-Known-Limitations) porte le reste de ce que cette version ne fait pas encore.

## Si quelque chose cloche

- **« Le panneau de mise à jour est revenu après que j'ai appuyé sur Later »** — **Later** ne le masque que pour cette session. Il revient à la prochaine ouverture de l'application, et il continue de revenir tant que vous n'installez pas.
- **« J'ai appuyé sur Install now et l'application a disparu »** — c'est **Restarting to apply the update…** qui fait son travail. Laissez-lui un instant et elle revient sur la nouvelle version.
- **« Update error et rien d'installé »** — rien n'a été changé et vous êtes toujours sur la version que vous aviez. Réessayez ; si cela continue d'échouer, installez la version depuis la page officielle à la main.
- **« L'application n'a jamais parlé de mise à jour alors qu'il y en a une »** — la vérification au démarrage est silencieuse quand elle échoue, ce à quoi une absence de connexion ressemble exactement. Ouvrez **Settings** → **Updates** et appuyez sur **Check for updates** pour voir la raison.
- **« Settings dit que je suis à jour mais je vois une version plus récente »** — l'application ne propose que ce que la page officielle des versions désigne comme la plus récente. Revérifiez plus tard, et installez cette version à la main si cela persiste.
- **« Le panneau de mise à jour n'affiche aucune liste de changements »** — les notes de cette version ne sont pas dans la forme que le résumé sait lire. Le numéro de version et les boutons sont tout le panneau, et l'installation fonctionne normalement.
- **« J'ai mis à jour et un calendrier, une série ou l'échelle ressemble encore à l'ancienne »** — les nouvelles données arrivent au premier démarrage de l'application après l'installation. Fermez complètement l'application, rouvrez-la, puis relancez AMS2 pour que le jeu relise les grilles.
- **« J'ai mis à jour et ma carrière a disparu »** — aucune mise à jour ne touche à `saves`. Regardez quel emplacement affiche **Active** sur l'écran **Play** ; un autre est peut-être sélectionné.
- **« Le panneau ambre dit que ma version d'AMS2 n'est pas prise en charge »** — le jeu a été mis à jour avant le mod. **Check for a mod update** d'abord, et seulement ensuite **Continue anyway (at your own risk)**.
- **« Les nouvelles voitures de la dernière mise à jour d'AMS2 n'ont pas de photo »** — **Settings** → **Game assets** → **Regenerate**. Cela garde les images que vous avez et ne fabrique que celles qui manquent.
- **« Le coin dit REP mais ce nombre ressemble à mon ELO »** — c'est votre Rating. L'étiquette est fausse et sera corrigée. Les points de réputation sont dans **Market**, sous **REPUTATION**.
- **« Je suis sur quelle version ? »** — en bas à gauche de l'écran **Play**, ou dans **Settings** → **Updates**. Les deux impriment le même numéro, et c'est celui à citer.

## Voir aussi

- [Mise à jour et désinstallation](FR-Updating-And-Uninstalling)
- [Configuration requise et compatibilité](FR-Requirements-And-Compatibility)
- [Où vit votre sauvegarde](FR-Where-Your-Save-Lives)
- [**Settings**](FR-Settings)
- [Limites connues](FR-Known-Limitations)
- [Signaler un bug](FR-Reporting-A-Bug)
- [Glossaire](FR-Glossary)

---

[English](Versions-And-Updates) · [Español](ES-Versions-And-Updates) · [Português](PT-Versions-And-Updates) · [Italiano](IT-Versions-And-Updates) · [Deutsch](DE-Versions-And-Updates) · **Français** · [Русский](RU-Versions-And-Updates) · [한국어](KO-Versions-And-Updates)

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
