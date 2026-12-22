# Helping with your language

The app ships in thirteen languages, and this page covers how you pick one, what the switch changes, what it leaves alone on purpose, and what to send when a line reads badly.

## Thirteen languages

English, Spanish, German, French, Italian, Portuguese (Portugal), Portuguese (Brazil), Russian, Korean, Simplified Chinese, Turkish, Polish and Hungarian. A new install starts in your system language. Some of the translations are a first pass, so expect odd sentences; anything not translated shows in English.

The language files are public at `github.com/thingsbyjosh/zta-releases`, in the `locales` folder, with a guide on how to send a correction, or a whole new language, as a pull request. Accepted changes ship with the next version.

## Picking it at setup

The first screen of first-time setup is headed **Zero to Apex**, under the kicker **Welcome**, with **Step 1 of 5** in the top corner. Below the heading sits **Language** with the choices. Press one and the wizard changes language on the spot, so you can see the choice take before you go any further. Nothing else in setup depends on which one you press.

You can change it at any time afterwards.

## The language button

The top bar carries a flag that opens the list of languages, each with its own name. Pick one and everything redraws at once: tabs, panels, buttons and the mail already in **Inbox**. The driver card you fill in when you start a career has it too. The choice is saved the moment you make it, and the app opens in it next time.

## What follows the switch

Everything the mod writes for you. Mail in **Inbox** included: messages you read weeks ago change too, because the mod keeps what a message says rather than the finished sentence, and builds the sentence in whichever language you are in when you open it.

It also covers what the mod draws over Automobilista 2 while it sets a race up: the loading cover and its rotating tips, the **ALL SET** notice on the game's race screen, the **CHECK THE SETUP** version of that notice when something did not land, and the **SHARED MEMORY OFF** warning.

The game side is told your language when the app links to the game, and again every time you change it. English is what it falls back to. So a notice over the game in English while the app is in Spanish is the fallback showing, not a missing translation.

### The tabs, in English and Spanish

The wiki names every tab in English. This is what the same tab says in Spanish.

| English | Spanish |
|---|---|
| **Hub** | **Inicio** |
| **Race** | **Carreras** |
| **Tree** | **Árbol** |
| **Championships** | **Campeonatos** |
| **Times** | **Tiempos** |
| **Paddock** | **Paddock** |
| **Sponsors** | **Sponsors** |
| **Memories** | **Recuerdos** |
| **Profile** | **Perfil** |
| **Inbox** | **Correos** |
| **Garage** | **Garaje** |
| **Skins** | **Skins** |
| **Settings** | **Ajustes** |

Three of them do not move, because **Paddock**, **Sponsors** and **Skins** are the words people use in both languages. **REP**, **ELO** and **XP** are abbreviations you will see across screens.

## What stays in one language on purpose

Names. Drivers, teams, series, championships, car classes, cars and tracks keep the name they have, and so does the sender on a message. They are names rather than words.

Anything you have to go and find inside Automobilista 2 keeps the game's own wording. The shared memory warning is the clearest case: in Spanish the sentence around it is Spanish, but the setting is still called **Shared Memory** and the value you have to select is still **Project CARS 2**, because that is what the AMS2 menu calls them. Translating those would send you looking for something that is not there.

Automobilista 2 has its own language setting, in its own options, and the two are separate. Putting the app into Spanish does not translate the game's menus, and putting the game into another language does not translate the mod.

One message behaves differently from the rest. An invitation to a special event carries the event's title in the language you were in when the invitation arrived, and that title stays put. Switch afterwards and the message rebuilds around a title that does not move, while the event's own screens use whichever language you are in now.

## This wiki's languages

The wiki is written in English and has versions in German, Spanish, French, Italian, Korean, Portuguese (Brazil) and Russian. Each version quotes the labels as the app shows them in that language; the few that stay in English are the ones the app still shows in English. The table above gives the tab names in English and Spanish; [[Glossary]] carries the rest of the career vocabulary.

## When a line reads wrong, send it

Wrong text is worth reporting even when you can work out what it meant. These are the kinds worth sending.

- A phrase that is wrong, or one that is technically right and still points you the wrong way.
- Text cut off, or running out of its box. Spanish sentences come out longer than English ones, so a panel that fits in one language can overflow in the other.
- A gap in a sentence where a name, a team or a number should be. A value that never arrived is left out rather than shown as a placeholder, so it reads as a missing word rather than as an error.
- A short code with dots or underscores in it where a word should be, on a tab or a button. That is a label that failed to resolve, and it is always a bug.

Send the screen it is on, which language you were in, and a screenshot. For a message, its subject is enough to find it. **Settings** → **Support** → **View log** opens the activity log, whose opening line records both the language your PC reports and the language the app is running in, which settles half the question before anyone asks. The app and the notices the mod draws over the game share their wording, so one correction normally lands in both.

## If something looks wrong

- **"The app opened in the wrong language"** - pick yours from the flag in the top bar. The choice is saved.
- **"Half the screen is Spanish and half of it is English"** - the English lines are the fallback: those particular lines have no Spanish version yet. Worth a report, with the screen named.
- **"The app is in Spanish but the notice over the game is in English"** - the game side falls back to English until the app tells it otherwise, which happens when the two link up. Link them again and look at the next race.
- **"A tab or a button shows a short code instead of a word"** - a label failed to resolve. Always a bug, in either language.
- **"AMS2's own menus are still in English"** - the language button does not touch the game. AMS2 has its own language setting in its own options.
- **"A sentence has a hole in it where my team should be"** - the value never arrived, and a missing value is dropped rather than printed as a placeholder. Send the message subject.
- **"The Spanish text runs out of its panel"** - report it. Spanish runs longer than English, and a box that fits one can be too small for the other.
- **"A driver or a team name did not translate"** - names are never translated, in either direction. Neither are car classes, series or tracks.
- **"An old special event invitation kept the other language in its title"** - the title was frozen into the message when it arrived. The event's own screens follow your current language.

## See also

- [[Installing]]
- [[Settings]]
- [[Inbox]]
- [[Glossary]]
- [[Reporting-A-Bug]]
- [[Known-Limitations]]
- [[Special-Events]]

---

**English** · [Español](ES-Helping-With-Your-Language) · [Português](PT-Helping-With-Your-Language) · [Italiano](IT-Helping-With-Your-Language) · [Deutsch](DE-Helping-With-Your-Language) · [Français](FR-Helping-With-Your-Language) · [Русский](RU-Helping-With-Your-Language) · [한국어](KO-Helping-With-Your-Language)

_Zero to Apex 0.8.3 - page reviewed 2026-12-22._

_This wiki is regenerated from the app itself; edits made here are overwritten._
