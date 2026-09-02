# Skins

The tab that lists livery packs for Automobilista 2, tells you which of them your game already has, and installs one from a file you drop on the window.

## What the screen is

**Skins** sits between **Garage** and **Settings** in the left column. The caption above the title still reads **SETTINGS · CONTENT**, left over from when this lived inside **Settings**; it is a tab of its own now.

The title is **Recommended liveries**, and the line under it — **install opens the entry on overtake.gg — auto-download coming later** — is the honest summary of the screen. It does two things: it points you at packs worth having, and it unpacks one you have already downloaded into your game. The grid is a shortlist we keep, not a search of everything ever published.

Nothing here costs credits. While the list is being read you get **Loading…** in the middle of the screen.

## Reading a card

Each card is one pack.

The picture is a car from that pack, and not always the headline one. It is chosen from the cars the pack covers, preferring one that has a photo on your PC; safety, pace and medical cars are skipped as long as any other car will do, which is why a pack that ships one does not advertise itself with it. In the top left corner sits the class in capitals — **GT3 GEN 2**, **LMDH**, **F-RETRO GEN 1** — with **+1** appended when the pack covers a second class.

Under the picture: the title, then how many liveries it carries and who made it, as **36 liveries · by {author}**. A resource that is a single paint rather than a pack says **individual livery** in place of the count.

Below that, a row of chips. A pack covering more than one class gets one chip per class. Then the season, usually a year and sometimes a range like **1997-1998**; a set that is not tied to one season, or not tied to reality at all, carries a word there instead.

The bottom strip of the card:

| What you see | What it means |
|---|---|
| **INSTALL ↗** | Your game does not have it. The button opens the pack's entry on overtake.gg, where you download the file yourself. |
| **OPENED ✓** | You clicked that button already, this visit. It is a reminder, not a state — leave the tab and it goes back to **INSTALL ↗**. |
| **28/28** and **INSTALLED** | Your game has this pack. The green figure is how many of its liveries were found, against how many it carries. |
| **NO PREVIEW** over a diamond | No photo exists for that car on your PC. The pack is fine; the picture is missing. |

## Finding a pack

The search box, **Search liveries, teams, series…**, matches the pack title, the author and the class. Type `gt3` and every GT3 pack answers.

The buttons beside it filter by class: **ALL**, then one button per class present in the list. On the right, **{shown} of {total}** counts what is on screen against what the filters left. **No results** replaces the grid when nothing matches, and a **Load more** button appears under the grid when the filtered list runs longer than one page.

Packs your game already has are sorted to the top; the rest follow by title.

## Getting the file

The app does not download anything for you yet. **INSTALL ↗** opens the pack's entry on overtake.gg in your browser, and you fetch the archive from there by hand.

## Installing it

The band under the title reads **Drag a skin pack (.zip / .rar / .7z) here to install it**, and beneath it, **You can drop the file anywhere in this window**. That second line is literal: while you are on this tab, anywhere in the window works. Drag the file over and the band lights up and changes to **Drop to install**. Drop one file at a time — if you drag several in at once only the first is read, and while an install is already running a new drop is ignored.

A panel takes over, headed **Install skin pack**:

1. **Analyzing pack…** while the archive is unpacked to a temporary folder. Nothing has been written to your game yet.
2. **{n} cars in this pack**, then a row per car with **{n} liveries** beside it. The rows use the game's own names for the cars, like `bmw_m4_gt3`, which is how you check the pack covers the car you wanted.
3. If the archive also carries AI drivers: **This pack also bundles AI drivers — only the skins are installed; your career manages the drivers.**
4. **Install** writes it. **Cancel**, or a click outside the panel, throws it away — but not while it is working.
5. **Installing {n} cars…**, then **Installed · restart AMS2 to see it** in green, at the right-hand end of the drop band.

What gets copied is the car folders under the archive's `Overrides` tree, into your AMS2 install's own `Vehicles\Textures\CustomLiveries\Overrides` folder, one folder per car. Everything the archive keeps outside that tree stays in the archive — readmes, screenshots, and above all the pack's own AI driver files, which would fight with the grids your career writes. Each install is written into the activity log, so it shows up in a bug report: **Settings** → **Support** → **Activity log** → **View log**.

**Install** only appears when the archive looks like a skin pack. When it does not, the panel says so and your only way out is **Cancel**.

Unpacking needs 7-Zip. The app ships with a copy and falls back to one already on your PC. When neither is there you get **Unpacking the file needs 7-Zip, and it was not found on this PC. Install it and drop the pack again.**, with a **Get 7-Zip** button that opens the download page in your browser. Nothing was written; drop the pack again once you have it.

## Restart the game, then look again

Automobilista 2 reads liveries when it starts, and so does the mod. Install a pack mid-session and the game you are in has not seen it. That is the whole of what **Installed · restart AMS2 to see it** means.

Launch the game again and three things arrive together: the cars wear the new paint on track, the card here turns **INSTALLED** with its count, and the real photos start replacing the factory ones. Those photos are built in the background from the pack's own preview images once the app reconnects to the game, and the screens swap over on their own — the card here, **Garage**, the pre-race **LIVERY** picker, **Memories**. Offers in **Market** and seat cards in **Paddock** still draw the factory paint; only the picture is out of date there, the car and the seat behind it are the right ones.

A paint whose override declares no preview image has nothing for the app to draw, so it keeps the factory photo while the car on track wears yours.

## What a pack changes, and what it does not

It changes how cars look. That is the whole of it.

On track, the grid takes the real names those paints carry, and each driver ends up in the car that carries their name — no more finding a driver in a rival team's colours because the factory slot happened to sit there. Drivers your career has already moved are the exception: once the market puts someone in a seat, they keep that seat's car, because that transfer is the thing you are meant to see.

It does not rename teams, does not change who lines up beside you, does not add or remove cars or paints, and does not touch your credits, your Rating or your reputation points. Those last two are the pair the app makes easy to confuse: the four-digit number behind the **REP** label in the top right corner is your **Rating**, not your reputation points. The label is in the wrong place and it will be corrected — [[Glossary]] puts the two numbers side by side.

Packs you installed by hand, outside this screen, count exactly the same. The mod reads the game's livery folder, not this catalog, so anything sitting in there shows up in the photos and in the grid names. What it will not do is light up a card here, because there may not be a card for it. [[Skins-And-Liveries]] covers your own paints, and what a livery is inside your career.

## What the INSTALLED badge is actually checking

It is strict on purpose. A pack counts as present only when the paints in your game carry exactly the names that pack ships, in exactly the slots it ships them in. That is why the count can read **19/28**: nineteen of its liveries are in place and nine are not, usually because a later pack for the same car overwrote part of it.

Two packs for the same car often share a few names — the same driver, the same number, two seasons apart. A shared name is credited to whichever of the two matches more of the paints actually in your game, which is the one you installed; the other is left with nothing to claim and stays unbadged. This is why installing a 2025 pack does not light up the 2024 one.

Read the count, not the badge. **19/28** tells you exactly how far the pack got.

## Removing a pack

There is no uninstall button here. Delete the car's folder from `Vehicles\Textures\CustomLiveries\Overrides` in your AMS2 install and restart the game; the car goes back to its factory paints.

**Restore originals**, in the bottom left of the screen with the **Play** button, is a different thing. It hands back your own AI grid files and removes the ones the mod writes. It does not touch installed liveries.

## If something looks wrong

- **"I installed a pack and the cars look the same"** - Automobilista 2 reads liveries at startup. Close the game and start it again with **Play**, in the **Session** panel on **Hub**.
- **"I restarted and the card still doesn't say INSTALLED"** - the paints in your game do not carry the names that pack ships. Check you dropped the right archive, and that a second pack for the same car has not gone in over it.
- **"It says 12/31 instead of 31/31"** - only some of that pack's liveries are in place. The usual cause is another pack for the same car installed afterwards.
- **"I have two packs for one car and only one says INSTALLED"** - the badge goes to the one matching more of your paints. That is the one your game is using.
- **"It says the file doesn't look like an AMS2 skin pack"** - there is no `Overrides` tree inside it. Some downloads are a readme or a manual, and some wrap a second archive inside; unpack that one yourself and drop the inner file.
- **"Unpacking the file needs 7-Zip"** - press **Get 7-Zip**, install it, then drag the pack in again. Nothing was written to your game.
- **"Couldn't install: game install path not configured"** - the app does not know where AMS2 lives. That folder is picked once, in the first-run wizard. See [[Linking-With-AMS2]].
- **"I dropped the file and nothing happened"** - it has to be a **.zip**, **.rar** or **.7z**, and you have to be on the **Skins** tab. Other tabs do not listen for it.
- **"The card says NO PREVIEW"** - no photo for that car exists on your PC. **Settings** → **Game assets** → **Regenerate** builds the missing ones from your own AMS2 install. If the car is DLC you do not own there is nothing to build from: see [[DLC-And-Missing-Content]].
- **"The card shows a car that isn't in the title"** - the photo is one car out of the pack, picked for having a picture. Open the pack's entry to see the whole set.
- **"The year chip says varios or ficticio"** - the pack is not tied to one season: several years, or fictional liveries. The catalog carries those two words untranslated.
- **"The whole grid says No results and I have not typed anything"** - the catalog did not load. Press **ALL** to clear the class filter; if it stays empty, report it with the log from **Settings** → **Support**.
- **"The tutorial bubble says I can buy liveries here"** - the **Catalog** bubble is wrong; nothing on this screen is bought. Choosing which paint your car wears is free, on the pre-race screen. What costs credits there is the car. See [[Pre-Race]].
- **"The caption says SETTINGS · CONTENT but I'm not in Settings"** - stale label. This screen used to live there.
- **"My rivals came out with generic names after I installed a pack"** - the pack renamed slots the grid was counting on, and the game dropped that car's grid entry without saying so. [[Rivals-And-Grids]] has what to do about it.

## See also

- [[Skins-And-Liveries]]
- [[Garage]]
- [[Pre-Race]]
- [[Rivals-And-Grids]]
- [[Glossary]]
- [[Settings]]
- [[Linking-With-AMS2]]
- [[DLC-And-Missing-Content]]

---

**English** · [Español](ES-Skins) · [Português](PT-Skins) · [Italiano](IT-Skins) · [Deutsch](DE-Skins) · [Français](FR-Skins) · [Русский](RU-Skins) · [한국어](KO-Skins)

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._

_This wiki is regenerated from the app itself; edits made here are overwritten._
