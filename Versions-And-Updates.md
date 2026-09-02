# Versions and updates

What the version number in the corner means, how a newer one reaches your PC, and what it touches when it arrives.

## Two version numbers that are not related

**Zero to Apex** has its own, and it reads like `0.6.5`. The **Play** screen prints it in the bottom left corner with a `v` in front, and **Settings** → **Updates** prints the same thing as **Current version:**. That is the number a bug report needs.

**Automobilista 2** has one too, and it belongs to the game. Each release of the mod is validated against specific builds of the game, and the app names them when it has to: press **Play** on a build that is not on that list and you get the amber **AMS2 version not supported**, with the version it read from your game and the ones this build supports. That panel is not saying your mod install is broken — usually the game patched and the mod has not caught up. [[Requirements-And-Compatibility]] covers what to do about it.

## How a new version reaches you

The app asks on its own, once, every time you open it, and there are two places where you see the answer.

The **Play** screen prints it on the bottom left line, right after the version: **You are up to date**, or **Version 0.6.5 available**, or the reason the check failed.

If there is something newer, a panel headed **Update available** also appears over whatever you were looking at, with the version number, a summary of what changed, **Install now** and **Later**. **Later** puts it away until the next time you open the app, so it comes back; it is not a permanent no. The panel never appears over a race you have already launched, and never over the **AMS2 version not supported** screen — that one carries its own **Check for a mod update** button, which turns into **Install now** when it finds one.

You can also ask at any moment, from **Settings** → **Updates** → **Check for updates**. Either way the answer is one line.

| Line | What is happening |
|---|---|
| **Checking…** | It is asking. The button is disabled meanwhile. |
| **You are up to date** | Nothing newer is published. |
| **Version 0.6.5 available** | There is. The button becomes **Install now**. |
| **Downloading… 47%** | **Install now** was pressed. The percentage is the download. |
| **Restarting to apply the update…** | The download finished and the app is closing itself to come back on the new version. |
| **Update error:** with a reason | The check or the download failed. |

**Install now** does the whole job: download, install, restart the app for you. Updates only ever come from the official release page, and the app installs only a release that carries the mod's own signature.

A failed check costs you nothing and installs nothing — you stay on the version you had. At startup it is also quiet: with no connection there is simply no panel, and the reason turns up on the **Play** screen line and in **Settings** → **Updates**. Press **Check for updates** again later, or fetch the release by hand.

Close Automobilista 2 before you install. The update leaves the game alone and does not close it for you, but the app restarts to finish, and a game already running keeps the build it started with. The app puts it in those words when you try to attach to a game that is already open: *AMS2 is already open. Windows only reads the overlay file when the game starts, so it has to be restarted. Any race in progress will be lost.*

## Reading what changed before you install

When an update is waiting, a **What's new** block sits under the version line — in the startup panel and in **Settings** → **Updates** alike, with the same text in both.

It is one headline per change, with the number of them counted beside it as **N changes**, grouped under the headings the release notes use: **Fixed**, **Added** and so on. Those headings stay in English even with the app set to Spanish, because they are copied straight from the notes. The list scrolls on its own when it is long.

**Show the detail** opens the paragraph behind each headline, and **Headlines only** folds them away again. The installation guide that the release page tacks on at the end is not a change and is not counted as one.

When a release's notes are not written in that shape, no list is drawn and the panel is just the version number and the buttons. Nothing is wrong; there is nothing to summarise.

## What an update does to your career

Nothing. Your careers live in `%LOCALAPPDATA%\ZeroToApex\saves`, and installing a version does not touch that folder. A career written by an older build is brought up to date as it loads, keeping its per-category difficulty, its weather mode, its yellow flag setting and its contracts, and it stays in the same slot with the same money, standings and race log. Uninstalling is the only thing that can remove a career, and only if you tick the box that says so. [[Where-Your-Save-Lives]] has the folder in detail, and copying `saves\profiles\` somewhere else is the backup if you want one anyway.

What an update does replace is the mod's own data: calendars, series, the ladder, the recommended livery list. That lands on the first app start after installing — which is the restart the updater already does for you, so by the time you are looking at the app again it has happened. Restart Automobilista 2 as well before your next race, because the game reads the grids once, when it starts.

## After the game updates, rather than the mod

Two things are worth doing.

New cars and tracks arrive without pictures until you run **Settings** → **Game assets** → **Regenerate**, which spells out what it will do: *Regenerate after an AMS2 update to pick up new cars and tracks. Existing images are kept; only missing ones are created.*

And if the mod does not support the new build yet, the amber **AMS2 version not supported** is what you meet at **Play**. **Check for a mod update** is the first thing to try; **Continue anyway (at your own risk)** is the second, and it means what it says.

## Labels this version gets wrong

Some things on screen are known to be wrong and are waiting on a future version. They are written down so you do not spend an evening deciding whether the mistake is yours.

The **REP** label in the top right corner, under your name, shows a four-digit number. **That number is your Rating, not your reputation points.** The label is in the wrong place and it will be corrected. Until then, read that corner as your Rating: your sporting level, the thing seats and your world rank are measured against. Your reputation points are the two- or three-digit number in **Market**, under the heading **REPUTATION**. After a race, **Results** shows both next to each other, an **ELO** card and a **REP** card, which is the quickest way to see that they are two separate numbers. [[Glossary]] sets out what moves each one.

[[Known-Limitations]] carries the rest of what this version does not do yet.

## If something looks wrong

- **"The update panel came back after I pressed Later"** - **Later** hides it for that session only. It returns the next time you open the app, and keeps returning until you install.
- **"I pressed Install now and the app disappeared"** - that is **Restarting to apply the update…** doing its job. Give it a moment and it comes back on the new version.
- **"Update error and nothing installed"** - nothing was changed and you are still on the version you had. Try again; if it keeps failing, install the release from the official page by hand.
- **"The app never mentioned an update and there is a new one"** - the startup check is silent when it fails, which offline looks exactly like. Open **Settings** → **Updates** and press **Check for updates** to see the reason.
- **"Settings says I am up to date but I can see a newer release"** - the app only offers what the official release page lists as the latest one. Check again later, and install that release by hand if it stays that way.
- **"The update panel shows no list of changes"** - that release's notes are not in the shape the summary reads. The version number and the buttons are the whole panel, and installing works normally.
- **"I updated and a calendar, a series or the ladder still looks like the old one"** - the new data lands on the first app start after installing. Close the app completely, open it again, then restart AMS2 so the game re-reads the grids.
- **"I updated and my career is gone"** - no update touches `saves`. Check which slot shows **Active** on the **Play** screen; a different one may be picked.
- **"The amber panel says my AMS2 version is not supported"** - the game patched ahead of the mod. **Check for a mod update** first, and only then **Continue anyway (at your own risk)**.
- **"New cars from the last AMS2 update have no photo"** - **Settings** → **Game assets** → **Regenerate**. It keeps the images you have and only makes the missing ones.
- **"The corner says REP but that number looks like my ELO"** - it is your Rating. The label is wrong and will be corrected. Reputation points are in **Market**, under **REPUTATION**.
- **"Which version am I on?"** - bottom left of the **Play** screen, or **Settings** → **Updates**. Both print the same number, and that is the one to quote.

## See also

- [[Updating-And-Uninstalling]]
- [[Requirements-And-Compatibility]]
- [[Where-Your-Save-Lives]]
- [[Settings]]
- [[Known-Limitations]]
- [[Reporting-A-Bug]]
- [[Glossary]]

---

**English** · [Español](ES-Versions-And-Updates) · [Português](PT-Versions-And-Updates) · [Italiano](IT-Versions-And-Updates) · [Deutsch](DE-Versions-And-Updates) · [Français](FR-Versions-And-Updates) · [Русский](RU-Versions-And-Updates) · [한국어](KO-Versions-And-Updates)

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._

_This wiki is regenerated from the app itself; edits made here are overwritten._
