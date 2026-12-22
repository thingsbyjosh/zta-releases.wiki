# Frequently asked questions

Short answers to the things people ask most, each one pointing at the page that goes into it properly.

## Rating and REP are two numbers

Under your name, in the top right corner of every screen, the app prints **RATING** and a four-digit number. That is your sporting level, the one a team measures you against.

Your reputation points are a different number. They start at 0, stay two or three digits for a long time, and show on **Results** as the **REP** card, next to the **ELO** card, each with its own before, after and change.

Knowing which is which decides how you read a requirement. A four-digit requirement is asking for Rating. A seat locked with **Requires Title reputation (REP 400)** is asking for reputation points.

Neither number opens categories. Your career level does that, XP raises it, and each level also asks for a racing licence. [[Glossary]] separates them and says what moves each one.

## What does version 0.8.3 need?

Automobilista 2 **1.7.0** (builds 1.7.0.24 and 1.7.0.25). On older builds the app answers **AMS2 version not supported**. If you stay on the `previousbuild` branch on Steam, keep Zero to Apex 0.8.2. Back up `%LocalAppData%\ZeroToApex\saves` before installing, do not open an updated career with 0.8.2 again, and afterwards go to **Settings** → **Game assets** → **Regenerate**. [[Versions-And-Updates]]

## Racing licences

From 0.8.3 you earn licences by racing, from the National licence up to the super licences, and AI drivers need them too. **Profile** → **Racing licences** shows what you hold, what comes next and what is about to expire. A team that cannot sign you says which licence is missing. Careers you already have receive the licences their results earned. Formula championships set before 2015 need none: buy the car and pay for the race. [[Glossary]] has the requirements.

## Patreon tiers

Patrons on higher tiers are recognised from 0.8.3. Sign out of Patreon in the app (**Disconnect**) and connect again to refresh your tier.

## Before you install

You need Windows 10 or 11 on 64-bit, and Automobilista 2 bought through Steam and launched at least once so the game has written its user folder. Linux, Proton and the Steam Deck are not supported and are not tested. [[Requirements-And-Compatibility]] explains why that answer is firmer than "it's just a Windows app".

You do not need every DLC. On **Tree**, the categories that need paid content carry a purple **DLC** tag; the rest run on content the game already gave you. A missing circuit does not cancel a round, it moves it, and the card in **Race** says so with **⇄ swapped**; a category with no car you can use locks instead, with **Requires DLC** and the name of the pack. [[DLC-And-Missing-Content]]

Triple screens are supported. What stops a triple-screen rig is almost always the display mode behind it, because those setups are usually left in fullscreen and the first-run wizard's **Display requirement** step will not go green until it reads borderless. **Fix it for me** sets it with the game closed.

Scanners do sometimes react to the app, because giving you a career mode means attaching a layer to the game while it runs. The download is signed and every release publishes a list of SHA-256 hashes, so you can check the file you have before running it. If you decide to make an exception, three folders cover what the app touches: the folder you installed into, `%LOCALAPPDATA%\ZeroToApex`, and your Automobilista 2 game folder. [[Installing]] has the full order to work through, quarantine first. Antivirus has a screen of its own, **AMS2 bridge could not start**, so it is never the cause of a launch timeout.

Everything the career does is single-player. Your race is written into Automobilista 2's own Custom Race and the result read back out of it, so none of this touches online lobbies, and there is no co-op or shared career planned. [[Known-Limitations]]

## The app has to launch the game

Press **Play**. The app puts its bridge file into your Automobilista 2 folder, starts the game through Steam, and stays in conversation with it. Launching AMS2 yourself, from Steam or a shortcut, gives you plain unmodded AMS2: Windows only reads that file when the game starts, so a game already running cannot be joined afterwards. There is no setting that changes this, and the button offers **Restart AMS2** instead. [[Linking-With-AMS2]]

Two settings inside the game have to be right. **Shared Memory** must be set to **Project CARS 2** in the game's system options, with a restart afterwards — without it the mod never sees your race start or finish, so nothing is scored. And AMS2 must run in borderless, because the app covers the game window while you manage your career and hands the screen back when you drive. The first-run wizard checks both. [[Required-AMS2-Settings]]

**AMS2 didn't start in time.** is not the end of the attempt. The app waits about two minutes, and the usual causes are Steam-side: an update, a shader build after a game patch, a cold disk, or Steam's own launch picker sitting open waiting for an answer nobody gave it. Leave the app open — it links itself when the game finally answers.

**Connecting…** for a while means nothing on its own, because AMS2 takes far longer than a few seconds to reach its own main menu, and longer still in VR. Only treat it as a real problem once the game has been sitting at its main menu for a while. The one cause worth knowing is that a single copy of the game can hold the link: with two copies of AMS2 open, neither one connects. [[Troubleshooting]]

## Setting up the race

While the mod writes your race, leave the mouse, keyboard and wheel alone until the cover lifts. One click of yours lands in the same menu and undoes it. Then read the pill instead of glancing at it.

| Pill | What to do |
|---|---|
| **ALL SET** | Start. Several values do not appear on the Custom Race screen until the race loads, so do not "correct" anything. |
| **CHECK THE SETUP** | Part of it did not land, and the line under it names the groups. **CAR** or **TRACK** there means the race is not the one your calendar says. Back out and launch again. |
| **SHARED MEMORY OFF** | This race will not be scored at all. Fix the setting in AMS2 and restart the game before you drive. |

Three things make a setup land halfway: a preset left active in the game, which filters the track list and writes its own rules into the same screen the mod writes into; a car or circuit you changed by hand in the game's menus between launches; and, in VR, a desktop window that is minimised or hidden while the mod is driving it. On a multiclass weekend **RIVALS** reading back differently is expected — the game takes over how the cars are split between the classes.

The number that matters for how long you will be out there is the big one under **RACE LENGTH**, not the round's own header: a six-hour round at 25% is still an hour and a half. Shortening a calendar race costs you nothing, because the prize is the round's prize whatever distance you drive. Special events are the exception and say so under the buttons. If the selector is greyed out, look for the gold lock chip in the header: **ASSESSMENT: ALL FIXED**, **TRYOUT: TEAM CAR** and an accepted stand-in drive fix the length, while **SET BY CONTRACT** and **CHAMPIONSHIP LIVERY** do not. [[Weather-And-Race-Format]] · [[Pre-Race]]

## Results that do not arrive, and results that read wrong

Crossing the line and leaving the race are two different steps, and the app waits for the second. Read the title on the waiting screen: **Race launched** means the race is not scored yet, **Race scored** means your result exists and it is waiting for you to quit the session and get back to the game's main menu.

A race that never counted at all is almost always **Shared Memory**. Before the start, the pill in the game would have read **SHARED MEMORY OFF**. The other cause is a race that is not the one the app set up — change the track or the class in the game's own menus after the mod wrote your race and the result is thrown away. That applies to the calibration race too, which is why it can keep being asked for after you have driven it.

Going back to the garage is a retirement, so you get **DNF** rather than the place you were running in. If you are done early, use the game's own **Simulate to end** before you leave the session. Penalties are not read at all: the mod watches contact, invalidated laps, black flags and damage, so a pit-lane speeding penalty reaches you only through the position you finish in, and a time penalty the game adds after the flag arrives too late to be seen. [[Reading-Your-Results]] · [[Known-Limitations]]

**P0** and zero points on a championship you have joined is not a wiped season. **MY CHAMPIONSHIPS** prints your place in the series table, and you are not in that table until a round of it settles. In **Times**, a dash in **GAP** means "no reliable gap here" and never "lapped", and the log keeps your last 80 races. [[Championships]] · [[Times]]

## Money

You start with 20,000 credits. Being broke does not end a career: the balance cannot go below zero, the launch button turns into **Need · Cr N** and simply does nothing, and the season insurance premium is skipped rather than charged, then taken later when you can cover it.

You can sell the cars you own, from **Garage**. A car sells for a share of its price that drops with the distance you have raced in it, and it pays according to what you paid for it. You cannot sell a car entered in a race that has not settled, the only car covering an active contract, or a gift. Cars bought before 0.8.3 are still resold the old way.

The sponsorship shop is not a tab. It is a step after **Results**, and it only opens when you finish in the top three of your class. One you walked away from waits for you: **Sponsors** carries **Shop pending from your last race — Open** until you use it. [[Card-Shop]] · [[Sponsor-Cards]]

Two bills get mixed up. The **Deductible** on **Results** is your excess on that weekend's repairs, and it grows with how hard the car was hit. The **Insurance premium** at **Season end** is the yearly one, billed for your contracts when the year turns.

A series that feels like it pays nothing usually has a car problem rather than a purse problem. The period categories and the top prototypes run on thin purses on purpose: renting there can cost more than winning pays, and the same series turns profitable in a car you own. The same sum is worth doing before a special event. [[Money]] · [[Special-Events]]

## Contracts, offers and the calendar

There is no Market tab and no negotiation table. Everything about seats lives in **Paddock**, in four tabs: **Offers** (what a team proposes, you sign or decline), **Drivers wanted** (open seats you apply for against other candidates), **My contracts** and **The paddock**.

Applying puts you on a shortlist and the team decides after two of your races or three weeks, whichever comes first. If it asks for a test drive, winning it gives you the seat. A refusal names the reason, including a missing licence.

Each championship opens its own transfer window when three rounds are left and closes it two weeks after its final round. Your first season starts with offers after the calibration race.

The clock only moves when you move it, and it never runs backwards. Entering a round that is weeks away moves time forward day by day, after a confirmation that tells you the rounds you will lose and the offers that expire on the way. **Advance time** also has **+1 day** and **+1 week**.

Skipping a round of a contracted series counts as a no-show, up to three: the warning shows how many you have, and at the limit the team ends the contract, charges the break clause and takes reputation off you. Joining mid-season closes the earlier rounds without counting them. Two rounds on the same day clash. Under a contract the car and livery are the team's, marked **SET BY CONTRACT** on the pre-race screen. [[Contracts]] · [[The-Driver-Market]] · [[The-Clock-And-The-Calendar]]

## The AI, and the field around you

**Career pace**, the Easy / Normal / Hard choice you make when you create the career, scales the money, REP and XP you earn by a quarter either way. It does not touch the AI. You can change it later in **Settings**, and it applies from your next result.

The AI level is a separate block in **Settings**, on AMS2's own 70 to 120 scale. **Medium** never goes under 80 because 80 is the bottom of its band; **Easy** is the preset that runs below it, and **Adaptive** and **Fixed** both reach 70. On a preset the number comes from the level of the series you enter, so a low-level series stays gentle however high the band goes — **Fixed** is the mode that runs exactly the number you type, everywhere. Nothing about the year change raises any of it.

On **Adaptive**, the big number on the card is your level — the average across your categories plus your **Manual trim** — while a race runs at that category's own number, which is why the app and the game can disagree. Hover the number and read **BY CATEGORY**.

Aggression on **Low** does not disarm the field. It lowers how hard everyone attacks and defends; the rival written aggressive is still the most aggressive car out there, and above **Medium** the game flattens every driver into the same value. One race ignores the setting entirely: a **Superlicense Test** always runs at maximum. [[Difficulty-And-Adaptive-AI]]

When driver grids change, the app reloads them in the running game, also after you leave a race early. It asks you to restart only if that fails, with **The grids on track are out of date** and a **Restart AMS2 now** button. If you do not recognise the names at all, the grid was thrown away rather than left stale, and a livery pack that renamed the paints the grid points at is the usual reason. Your own custom AI files are never destroyed: the first time the mod touches a class it sets your file aside and keeps it, and **Restore originals** hands them all back. That restore holds until the next launch, because **Play** writes the grids again. [[Rivals-And-Grids]]

## Content, skins and events

A car that vanishes from **Garage** the first time you connect was not deleted. Before AMS2 has run once alongside the app, nothing is filtered; the first reading of your install takes out what you cannot use. **Settings** → **Content & DLC** → **Manage** names the pack and which of the three reasons applies — **Not detected**, **Not in your Steam account**, or a row you set to **Off** yourself. [[Garage]] · [[DLC-And-Missing-Content]]

A skin pack that will not show **INSTALLED** is being judged on the paints it can find in your game, not on the file you dropped. Restart AMS2 first, because the game only reads liveries at startup. Having 7-Zip installed matters only for unpacking the archive, and the app says so outright when it is missing. [[Skins]] · [[Skins-And-Liveries]]

Special events run on the real-world clock, not on your career date, so advancing the clock neither opens nor closes one. Only a **LIVE** card is clickable; **NEEDS {PRODUCT}** means the event runs on content you do not own and opens by itself once you do; a hatched **SUPPORTER CONTENT** veil sends you to Patreon instead of into the race. The credits are the only reward announced in advance — the REP purse turns up on **Results**, and the XP is small on purpose, because an event is scored as an entry-level race. [[Special-Events]]

## In the headset

Two switches get mixed up. **Game launch mode** is what starts the game in VR — **Flat** or **VR**, with the runtime choice beside it as **SteamVR**, **Oculus VR** or **Choose in Steam**. **VR overlay panel** is something else: the floating panel that shows the app inside the headset. Turning the panel off does not stop you playing in VR, and turning it on is not what makes VR work.

The panel starts when you press **Play**, not when you open the app, so the order that works is press **Play**, then put the headset on while the game loads. It deploys in the menus and retracts while you drive, and nothing brings it back while you are on track. **Choose in Steam** is the route motion-rig compensation needs, and it arms nothing in the headset, because the app cannot know which option you clicked in Steam's own picker. [[Playing-In-VR]] · [[Navigating-Without-A-Mouse]] · [[VR-Troubleshooting]]

## Your save, updates and getting help

Your career lives in `%LOCALAPPDATA%\ZeroToApex`, not inside your AMS2 save, and updates never touch it. You can hold three careers at once, one per slot, each with its own money, contracts and per-category difficulty. Back one up by closing the game and copying its folder out of the saves folder. [[Where-Your-Save-Lives]]

The app checks for a new version every time it opens. **Later** hides that panel until the next time you open the app rather than declining for good, and **Install now** downloads, installs and restarts the app for you. Restart AMS2 afterwards as well, so the game re-reads the grids. [[Versions-And-Updates]]

Uninstalling leaves your careers alone unless you tick **Delete the application data** on the uninstaller's confirmation page. It puts your original AI files back and removes the file it loads through; what it deliberately does not touch is the game's livery folder, because those paints are game content and other people's packs live there too. [[Updating-And-Uninstalling]]

The app is available in thirteen languages: English, Spanish, German, French, Italian, Portuguese (Portugal and Brazil), Russian, Korean, Simplified Chinese, Turkish, Polish and Hungarian. Pick yours from the flag in the top bar. [[Helping-With-Your-Language]] covers fixing a translation or adding another.

When you report something, the files to attach are the ones behind **Settings** → **Support** → **View log**, and the version to quote is on **Settings** → **Updates** as **Current version:**. Every launch attempt, every charge, every difficulty change and every dropped link is written into that folder. [[Reporting-A-Bug]]

## If something looks wrong

- **"I win every race without driving and the results look fake"** - **Race simulation (debug)** is on. Look for the amber **SIM** chip in the top bar; the switch is in **Settings** → **App preferences**, with a copy on the **Play** screen.
- **"My tabs disappeared"** - they hide while a race is launched. **Back** returns you to **Hub**, and they come back once the result is in.
- **"I'm stuck on the hands-off screen"** - it never blocks: it counts down and fires the race itself, and **Continue** skips it. Whatever is stalled is behind it, in the game.
- **"I got a DNF for a race I never entered"** - you were enrolled in it. A contract enrols you in the season you sign for.
- **"Two races days apart and the app calls it a clash"** - a round occupies its weekend, not just its date, and the bigger the category the more of the weekend it takes.
- **"I can't pick my livery any more"** - a contract fixes the car and the paint. The pre-race header says **SET BY CONTRACT**.
- **"The standings count me twice"** - the tables are filed under the name the game reports, not the one on your driver card. After a rename the mod merges your rows; see [[Known-Limitations]].
- **"I have the super licence and the rounds are still locked"** - that championship is also a closed grid. The licence opens it; the seat still comes from a contract. [[Superlicenses]]
- **"A calendar round refuses the click"** - look for **By invitation**, **Requires superlicense**, **Requires DLC** or **One race per day** on the card.
- **"P4 is filed below P3"** - correct. Prototype classes count down, so P4 is the entry one. Read the level off the column in **Tree**.
- **"Every car in the app looks the same"** - the car photos are built from your own copy of the game and you skipped that step. **Settings** → **Game assets** → **Regenerate**.
- **"There is a safety car in every race"** - **Safety car / Full Course Yellow** defaults to **On** and forces the rule on across the calendar. **Off** removes it.
- **"My tyres never wear"** - **Tyre wear** on **Inherited** means your own Automobilista 2 setting is the one running. With it **On**, the mod scales wear for shorter races.
- **"Nothing shows up inside the game: no cover, no pill"** - something is wrapping the game's renderer, NVIDIA's Smooth Motion being the known one. The support log names it.
- **"The app is covering my game window"** - that is management mode, and it is why AMS2 has to run in borderless. It steps aside on its own when a race launches.
- **"The app closes itself with no error box"** - run the current build once, let it close, and send the panic log from the logs folder with your report.

## See also

- [[Glossary]]
- [[Troubleshooting]]
- [[Known-Limitations]]
- [[Your-First-Race-Start-To-Finish]]
- [[Required-AMS2-Settings]]
- [[Linking-With-AMS2]]
- [[Reading-Your-Results]]
- [[Money]]
- [[Contracts]]
- [[Difficulty-And-Adaptive-AI]]
- [[Where-Your-Save-Lives]]
- [[Reporting-A-Bug]]

---

**English** · [Español](ES-FAQ) · [Português](PT-FAQ) · [Italiano](IT-FAQ) · [Deutsch](DE-FAQ) · [Français](FR-FAQ) · [Русский](RU-FAQ) · [한국어](KO-FAQ)

_Zero to Apex 0.8.3 - page reviewed 2026-12-22._

_This wiki is regenerated from the app itself; edits made here are overwritten._
