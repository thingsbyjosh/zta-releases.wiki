# Versions et mises à jour

Ce que veut dire le numéro de version affiché dans le coin, comment une version plus récente arrive sur votre PC, et à quoi elle touche en arrivant.

## Deux numéros de version qui n'ont aucun rapport

**Zero to Apex** a la sienne, qui se lit comme `0.8.3`. L'écran **Jouer** l'affiche dans le coin inférieur gauche avec un `v` devant, et **Réglages** → **Mises à jour** affiche la même chose sous **Version actuelle :**. C'est le numéro dont un signalement de bug a besoin.

**Automobilista 2** en a un aussi, et il appartient au jeu. Chaque version du mod est validée contre des versions précises du jeu, et l'application les nomme quand il le faut : appuyez sur **Jouer** sur une version qui n'est pas dans cette liste et vous obtenez le panneau ambre **Version d'AMS2 non prise en charge**, avec la version lue dans votre jeu et celles que cette version du mod prend en charge. Ce panneau ne dit pas que votre installation du mod est cassée — en général, le jeu a été mis à jour et le mod n'a pas encore suivi. [Configuration requise et compatibilité](FR-Requirements-And-Compatibility) explique quoi faire.

## Passer à la 0.8.3

**Cette version ne fonctionne qu'avec AMS2 V1.7.0.** Sur des versions plus anciennes du jeu, l'app s'arrête avec **Version d'AMS2 non prise en charge**. Si vous restez sur la branche `previousbuild` dans Steam, gardez Zero to Apex 0.8.2.

1. **Sauvegardez vos sauvegardes avant d'installer** : `%LocalAppData%\ZeroToApex\saves`.
2. Mettez Automobilista 2 à jour en 1.7.0 et installez Zero to Apex 0.8.3. Vos carrières 0.8.2 se mettent à jour toutes seules quand vous les ouvrez. **Ne les ouvrez plus avec la 0.8.2** : elle ne connaît pas les nouvelles catégories d'AMS2 1.7.0.
3. Allez dans **Réglages** → **Assets du jeu** → **Régénérer**. Sans cela, les photos des nouvelles voitures et des nouveaux circuits ne s'affichent pas. Un avis sur l'Accueil et dans **Réglages** vous le rappelle.
4. Si vous êtes mécène Patreon, déconnectez-vous dans l'app et reconnectez-vous pour actualiser votre palier.

## Comment une nouvelle version vous parvient

L'application interroge d'elle-même, une fois, à chaque ouverture, et vous voyez la réponse à deux endroits.

L'écran **Jouer** l'affiche sur la ligne en bas à gauche, juste après la version : **Tu es à jour**, ou **Version 0.8.3 disponible**, ou la raison de l'échec de la vérification.

S'il y a du nouveau, un panneau intitulé **Mise à jour disponible** apparaît aussi par-dessus ce que vous regardiez, avec le numéro de version, un résumé des changements, **Installer maintenant** et **Plus tard**. **Plus tard** le range jusqu'à la prochaine ouverture de l'application, donc il revient ; ce n'est pas un refus définitif. Le panneau n'apparaît jamais par-dessus une course déjà lancée, ni par-dessus l'écran **Version d'AMS2 non prise en charge** — celui-ci porte son propre bouton **Chercher une mise à jour du mod**, qui devient **Installer maintenant** quand il trouve quelque chose.

Vous pouvez aussi demander à tout moment, depuis **Réglages** → **Mises à jour** → **Chercher des mises à jour**. Dans les deux cas, la réponse tient en une ligne.

| Ligne | Ce qui se passe |
|---|---|
| **Vérification…** | La demande est en cours. Le bouton est désactivé pendant ce temps. |
| **Tu es à jour** | Rien de plus récent n'est publié. |
| **Version 0.8.3 disponible** | Il y en a une. Le bouton devient **Installer maintenant**. |
| **Downloading… 47%** | **Installer maintenant** a été pressé. Le pourcentage est celui du téléchargement. |
| **Redémarrage pour mettre à jour…** | Le téléchargement est terminé et l'application se ferme pour revenir sur la nouvelle version. |
| **Update error:** suivi d'une raison | La vérification ou le téléchargement a échoué. |

**Installer maintenant** fait tout le travail : télécharger, installer, redémarrer l'application pour vous. Les mises à jour ne viennent jamais que de la page officielle des versions, et l'application n'installe qu'une version portant la signature du mod.

Une vérification qui échoue ne vous coûte rien et n'installe rien — vous restez sur la version que vous aviez. Au démarrage, elle est aussi discrète : sans connexion, il n'y a tout simplement pas de panneau, et la raison apparaît sur la ligne de l'écran **Jouer** et dans **Réglages** → **Mises à jour**. Appuyez de nouveau sur **Chercher des mises à jour** plus tard, ou récupérez la version à la main.

Fermez Automobilista 2 avant d'installer. La mise à jour laisse le jeu tranquille et ne le ferme pas pour vous, mais l'application redémarre pour terminer, et un jeu déjà lancé garde la version avec laquelle il a démarré. L'application le formule ainsi quand vous tentez de vous raccrocher à un jeu déjà ouvert : *AMS2 est déjà ouvert. Windows ne lit le fichier de l'overlay qu'au démarrage du jeu, donc il faut le redémarrer. Toute course en cours sera perdue.*

## Lire ce qui a changé avant d'installer

Quand une mise à jour attend, un bloc **Quoi de neuf** se place sous la ligne de version — dans le panneau de démarrage comme dans **Réglages** → **Mises à jour**, avec le même texte des deux côtés.

C'est un titre par changement, avec leur nombre indiqué à côté sous la forme **N changes**, regroupés sous les intitulés qu'emploient les notes de version : **Fixed**, **Added** et ainsi de suite. Ces intitulés restent en anglais même avec l'application réglée en espagnol, parce qu'ils sont recopiés directement des notes. La liste défile toute seule quand elle est longue.

**Voir le détail** ouvre le paragraphe qui se cache derrière chaque titre, et **Titres seulement** les replie. Le guide d'installation que la page des versions ajoute à la fin n'est pas un changement et n'est pas compté comme tel.

Quand les notes d'une version ne sont pas écrites dans cette forme, aucune liste n'est dessinée et le panneau se résume au numéro de version et aux boutons. Rien n'est cassé ; il n'y a simplement rien à résumer.

## Ce qu'une mise à jour fait à votre carrière

Vos carrières vivent dans `%LOCALAPPDATA%\ZeroToApex\saves`, et installer une version ne touche pas à ce dossier. Une carrière écrite par un build plus ancien est mise à niveau au chargement, dans le même emplacement. Certaines mises à jour changent la sauvegarde pour de bon : une carrière ouverte en 0.8.3 ne doit plus être ouverte avec la 0.8.2, copiez donc `saves` ailleurs avant de mettre à jour. En 0.8.3, les séries F1 1989, 1990 et 1991 suivent les nouvelles catégories du jeu, et vos voitures, voiture choisie, statistiques et difficulté restent avec la même série et la même livrée. [Où vit votre sauvegarde](FR-Where-Your-Save-Lives) détaille le dossier.

Une mise à jour remplace aussi les données du mod lui-même : calendriers, séries, l'échelle, la liste de livrées recommandées. Cela prend effet au premier démarrage de l'app après l'installation.

## Après une mise à jour du jeu, plutôt que du mod

Deux choses valent la peine d'être faites.

Les nouvelles voitures et les nouveaux circuits arrivent sans photos tant que vous n'avez pas lancé **Réglages** → **Assets du jeu** → **Régénérer**, qui explique ce qu'il va faire : *Régénère après une mise à jour d'AMS2 pour récupérer les nouvelles voitures et pistes. Les images existantes sont conservées ; seules celles qui manquent sont créées.*

Et si le mod ne prend pas encore en charge la nouvelle version du jeu, c'est le panneau ambre **Version d'AMS2 non prise en charge** que vous rencontrez à **Jouer**. **Chercher une mise à jour du mod** est la première chose à essayer ; **Continuer quand même (à tes risques)** est la seconde, et elle dit ce qu'elle veut dire.

## Si quelque chose cloche

- **« Le panneau de mise à jour est revenu après que j'ai appuyé sur Plus tard »** — **Plus tard** ne le masque que pour cette session. Il revient à la prochaine ouverture de l'application, et il continue de revenir tant que vous n'installez pas.
- **« J'ai appuyé sur Installer maintenant et l'application a disparu »** — c'est **Redémarrage pour mettre à jour…** qui fait son travail. Laissez-lui un instant et elle revient sur la nouvelle version.
- **« « Update error » et rien d'installé »** — rien n'a été changé et vous êtes toujours sur la version que vous aviez. Réessayez ; si cela continue d'échouer, installez la version depuis la page officielle à la main.
- **« L'application n'a jamais parlé de mise à jour alors qu'il y en a une »** — la vérification au démarrage est silencieuse quand elle échoue, ce à quoi une absence de connexion ressemble exactement. Ouvrez **Réglages** → **Mises à jour** et appuyez sur **Chercher des mises à jour** pour voir la raison.
- **« Réglages dit que je suis à jour mais je vois une version plus récente »** — l'application ne propose que ce que la page officielle des versions désigne comme la plus récente. Revérifiez plus tard, et installez cette version à la main si cela persiste.
- **« Le panneau de mise à jour n'affiche aucune liste de changements »** — les notes de cette version ne sont pas dans la forme que le résumé sait lire. Le numéro de version et les boutons sont tout le panneau, et l'installation fonctionne normalement.
- **« J'ai mis à jour et un calendrier, une série ou l'échelle ressemble encore à l'ancienne »** — les nouvelles données arrivent au premier démarrage de l'application après l'installation. Fermez complètement l'application, rouvrez-la, puis relancez AMS2 pour que le jeu relise les grilles.
- **« J'ai mis à jour et ma carrière a disparu »** — aucune mise à jour ne touche à `saves`. Regardez quel emplacement affiche **Actif** sur l'écran **Jouer** ; un autre est peut-être sélectionné.
- **« Le panneau ambre dit que ma version d'AMS2 n'est pas prise en charge »** — le jeu a été mis à jour avant le mod. **Chercher une mise à jour du mod** d'abord, et seulement ensuite **Continuer quand même (à tes risques)**.
- **« Les nouvelles voitures de la dernière mise à jour d'AMS2 n'ont pas de photo »** — **Réglages** → **Assets du jeu** → **Régénérer**. Cela garde les images que vous avez et ne fabrique que celles qui manquent.
- **« Je suis sur quelle version ? »** — en bas à gauche de l'écran **Jouer**, ou dans **Réglages** → **Mises à jour**. Les deux impriment le même numéro, et c'est celui à citer.

## Voir aussi

- [Mise à jour et désinstallation](FR-Updating-And-Uninstalling)
- [Configuration requise et compatibilité](FR-Requirements-And-Compatibility)
- [Où vit votre sauvegarde](FR-Where-Your-Save-Lives)
- [Réglages](FR-Settings)
- [Limites connues](FR-Known-Limitations)
- [Signaler un bug](FR-Reporting-A-Bug)
- [Glossaire](FR-Glossary)

---

[English](Versions-And-Updates) · [Español](ES-Versions-And-Updates) · [Português](PT-Versions-And-Updates) · [Italiano](IT-Versions-And-Updates) · [Deutsch](DE-Versions-And-Updates) · **Français** · [Русский](RU-Versions-And-Updates) · [한국어](KO-Versions-And-Updates)

_Zero to Apex 0.8.3 - page reviewed 2026-12-22._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
