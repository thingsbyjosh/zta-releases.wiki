# Helping with your language

The app ships in English and Spanish, and this page covers how you pick one, what the switch changes, what it leaves alone on purpose, and what to send when a line reads badly.

## Two languages, and no third one hiding

English and Spanish. That is the whole list. There is no other language waiting behind a setting, and nothing you can drop into your folder to add one: both are built into the app.

If your language is not there, the useful thing to do is say so on the channels in [[Reporting-A-Bug]], naming the language. That is the same place a badly written line goes, and a badly written line is worth more than it sounds.

The app does not read the language Windows is in. It opens in English and stays there until you say otherwise. If your machine is Spanish and the app came up in English, nothing is broken.

## Picking it at setup

The first screen of first-time setup is headed **Zero to Apex**, under the kicker **Welcome**, with **Step 1 of 5** in the top corner. Below the heading sits **Language** and two buttons, **English** and **Español**. Press one and the wizard changes language on the spot, so you can see the choice take before you go any further. Nothing else in setup depends on which one you press.

That is the choice the app remembers, and it is the only one it remembers.

## The EN / ES button

The top right of the app carries a button reading **EN** or **ES**. It shows the language you are in, not the one you would get, and pressing it swaps to the other. Everything redraws at once: tabs, panels, buttons, and the mail already sitting in **Inbox**. It sits between the credits and the window buttons, and unlike the tabs it stays on screen while a race is launched.

The driver card you fill in when you start a career has the same button in its own top right corner, so you are not stuck in the wrong language while typing your name.

One thing to know about it. That button switches the language for as long as the app is open; it does not change the language the app opens in. Close it and start it again and you are back to the one you picked at setup. There is no language row in **Settings**, so treat the corner button as a switch rather than a saved preference.

## What follows the switch

Everything the mod writes for you. Mail in **Inbox** included: messages you read weeks ago change too, because the mod keeps what a message says rather than the finished sentence, and builds the sentence in whichever language you are in when you open it.

It also covers what the mod draws over Automobilista 2 while it sets a race up: the loading cover and its rotating tips, the **ALL SET** notice on the game's race screen, the **CHECK THE SETUP** version of that notice when something did not land, and the **SHARED MEMORY OFF** warning.

The game side is told your language when the app links to the game, and again every time you press the button. English is what it falls back to. So a notice over the game in English while the app is in Spanish is the fallback showing, not a missing translation.

### The tabs, in both languages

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

Three of them do not move, because **Paddock**, **Sponsors** and **Skins** are the words people use in both languages. Inside **Paddock**, the sub-tabs **OPPORTUNITIES**, **THE PADDOCK** and **MY CONTRACTS** become **OPORTUNIDADES**, **EL PADDOCK** and **MIS CONTRATOS**. **REP**, **ELO** and **XP** are printed the same way on every screen in either language.

## What stays in one language on purpose

Names. Drivers, teams, series, championships, car classes, cars and tracks keep the name they have, and so does the sender on a message. They are names rather than words.

Anything you have to go and find inside Automobilista 2 keeps the game's own wording. The shared memory warning is the clearest case: in Spanish the sentence around it is Spanish, but the setting is still called **Shared Memory** and the value you have to select is still **Project CARS 2**, because that is what the AMS2 menu calls them. Translating those would send you looking for something that is not there.

Automobilista 2 has its own language setting, in its own options, and the two are separate. Putting the app into Spanish does not translate the game's menus, and putting the game into another language does not translate the mod.

One message behaves differently from the rest. An invitation to a special event carries the event's title in the language you were in when the invitation arrived, and that title stays put. Switch afterwards and the message rebuilds around a title that does not move, while the event's own screens use whichever language you are in now.

## This wiki is in English

The whole wiki is written in English and quotes every label in English, including the pages you would read with the app set to Spanish. The table above is the mapping for the tabs; [[Glossary]] carries the rest of the career vocabulary.

## One label that is wrong in both languages

The top right corner, under your name, prints **REP** and a four-digit number. That number is your Rating, not your reputation points. This is not a translation slip: the label itself is in the wrong place, and it reads **REP** in English and in Spanish alike, because those three letters are left as they are in both.

It will be corrected. Until then, read that corner as your Rating. Your reputation points are the small number under the heading **REPUTATION**, in **Paddock** → **OPPORTUNITIES**, and after a race **Results** puts the two side by side as an **ELO** card and a **REP** card so you can see them move apart. [[Glossary]] takes them properly apart.

## When a line reads wrong, send it

Wrong text is worth reporting even when you can work out what it meant. These are the kinds worth sending.

- A phrase that is wrong, or one that is technically right and still points you the wrong way.
- Text cut off, or running out of its box. Spanish sentences come out longer than English ones, so a panel that fits in one language can overflow in the other.
- A gap in a sentence where a name, a team or a number should be. A value that never arrived is left out rather than shown as a placeholder, so it reads as a missing word rather than as an error.
- A short code with dots or underscores in it where a word should be, on a tab or a button. That is a label that failed to resolve, and it is always a bug.

Send the screen it is on, which language you were in, and a screenshot. For a message, its subject is enough to find it. **Settings** → **Support** → **View log** opens the activity log, whose opening line records both the language your PC reports and the language the app is running in, which settles half the question before anyone asks. The app and the notices the mod draws over the game share their wording, so one correction normally lands in both.

## If something looks wrong

- **"I switched to Spanish, closed the app, and it opened in English again"** - the corner button lasts the session. The language the app opens in is the one you chose at **Step 1 of 5** of first-time setup, and nothing in **Settings** changes it.
- **"Half the screen is Spanish and half of it is English"** - the English lines are the fallback: those particular lines have no Spanish version yet. Worth a report, with the screen named.
- **"The app is in Spanish but the notice over the game is in English"** - the game side falls back to English until the app tells it otherwise, which happens when the two link up. Link them again and look at the next race.
- **"A tab or a button shows a short code instead of a word"** - a label failed to resolve. Always a bug, in either language.
- **"AMS2's own menus are still in English"** - the corner button does not touch the game. AMS2 has its own language setting in its own options.
- **"A sentence has a hole in it where my team should be"** - the value never arrived, and a missing value is dropped rather than printed as a placeholder. Send the message subject.
- **"The Spanish text runs out of its panel"** - report it. Spanish runs longer than English, and a box that fits one can be too small for the other.
- **"The corner says REP but the number looks like my rating"** - it is your Rating. The label is wrong and will be fixed. Your reputation points are under **REPUTATION**, in **Paddock** → **OPPORTUNITIES**.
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

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._

_This wiki is regenerated from the app itself; edits made here are overwritten._
