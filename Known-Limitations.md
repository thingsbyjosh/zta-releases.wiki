# Known limitations

The things Zero to Apex cannot do, and the ones it does in a way you would rather hear now than find out halfway through a season.

## The app has to start the game. There is no way round it.

The mod gets inside Automobilista 2 through a file the app drops into your game folder before the game launches, and Windows reads that file once, at startup. The file is only there while the app is open, and it is taken out again when you close it.

So AMS2 started from Steam, from a desktop shortcut or from the game folder is plain AMS2. No career, no grids of yours, no result recorded, no way to attach afterwards. Always go through **Play**.

VR changes nothing about this. **Game launch mode** with **VR** picked, and the **VR runtime** row under it — **SteamVR**, **Oculus VR**, **Choose in Steam** — only decide *how* the app starts the game. They do not give you a way to start it yourself and be linked. If AMS2 is already open when you press **Play**, the button becomes **Restart AMS2** and tells you why before it closes anything: **AMS2 is already open. Windows only reads the overlay file when the game starts, so it has to be restarted. Any race in progress will be lost.**

There is no setting to turn this off, and there will not be one.

## AMS2 reads what we write once, at launch

The game loads grids, liveries and career data when it starts and never looks again. Anything that changes while AMS2 is running reaches the track on the next launch, not before. That is the same restart in five different disguises:

| What changed | Where you see it | What it takes |
|---|---|---|
| Drivers moved seats after a signing or a rollover | Banner **The grids on track are out of date** — *Drivers have changed seats since AMS2 started. The game only reads the grids when it launches, so restart it to race against the new line-ups.* | **Restart AMS2 now**, on the banner |
| You installed a livery | **Installed — restart AMS2 to see it** | Restart |
| You changed **Most cars on track** | **New limit saved. AMS2 reads it when it starts — if the game is open right now, restart it to race with this limit.** | Restart |
| You switched career profile and the grids were rebuilt | **The grids were regenerated for this profile. Restart AMS2 to apply them.** | Restart |
| A new special event was published | It appears under **Special events** when you reopen the app | Restart the game; the invitation reaches your **Inbox** on the next start |

Special events are looked up every time the app opens, not on a timer, so reopening the app is what fetches them. With no connection, the ones you already had are kept and nothing is lost.

## Borderless only

AMS2 has to run in borderless window mode, checked in the first-run wizard, and there is no fullscreen mode and no switch to waive the requirement. If fullscreen gives your machine more frames than borderless, that gap is the price of running the mod at all: the app covers the game window in management mode and hands focus back when you press Race, and neither works against a window the game owns exclusively.

What you get back is that the app is not drawing over your race. From the moment a race launches it is minimised, and it only returns to the front once you are back at AMS2's main menu. **Settings** → **Auto-switch focus** turns that handover off if you would rather move the windows yourself. [[Required-AMS2-Settings]] has the full reasoning and the wizard step.

## What the mod costs you while you drive

The mod runs inside Automobilista 2, on the same thread that draws your frames, so it is not free. Two things in the app change what it costs, and both are worth trying before anything else:

- **Settings** → **Performance** → **Most cars on track** trims big grids to a number you pick. **No limit** leaves them alone. It applies the next time you launch the game.
- **Low RAM (experimental)**, at the bottom left of the **Play** screen: *Turn ON if AMS2 freezes for a long time (and its RAM shoots up) when you hit Race. It stops the mod from doing a heavy full-memory scan while the race loads.* That one is for a long freeze at launch, not for a hitch while driving.

A repeating hitch is not something you have to guess at. When a frame takes far longer than it should, the mod writes it into the log along with a breakdown of which part of its own work ate the time. **Settings** → **Support** → **View log** opens the folder. Put that in your report and the cause comes with it.

In VR there is one more case. The headset panel is supposed to deploy in the menus and retract while you drive. If it is convinced you are still in the menus it keeps mirroring the window all race, and that is felt as a steady stutter. The usual reason is Shared Memory being off in AMS2, which leaves the mod unable to tell a race from a menu — [[Required-AMS2-Settings]] has the setting.

## Motion rigs need Steam's own launch picker

Motion-compensation tools for a motion rig need AMS2 started in its OpenXR mode, and Steam only offers that mode through its own launch picker. The app's direct VR launches — **SteamVR** and **Oculus VR** — go straight past the picker, so they never reach it.

The way through is **Choose in Steam**, described in **Game launch mode** as exactly that: *'Choose in Steam' opens Steam's own launch picker — use it to pick AMS2's OpenXR mode (needed by motion-rig compensation tools).* The **VR runtime** row labels it **Opens Steam's launch picker — OpenXR, motion rigs, OpenComposite**.

It costs you two things. The floating panel inside the headset is not armed on that route, because the app cannot know which option you picked in the picker, so you manage your career on the monitor. And the app cannot answer the picker for you: if you leave it sitting there, the launch runs out of time and you get **AMS2 didn't start in time.** while Steam waits for a click.

## The headset keyboard has no accented letters

The **On-screen keyboard** you type driver and team names with inside the headset carries the plain Latin alphabet, digits, hyphen, full stop and apostrophe, plus **space**, **clear** and **done**. No Ñ, no accents, deliberately: every extra row is another row of keys to miss with your gaze.

If your name needs a character that is not on it, type it on the desktop, before you put the headset on or with the game closed.

## Penalties are not read

The mod watches your race through AMS2's shared memory channel, and that channel carries a short list: where you are running, laps done, whether you crashed, whether a lap was invalidated, whether you are under a black flag, and how much aerodynamic damage the car is carrying. That list is what the **Clean race** verdict is built from.

Penalties are not on it. A pit-lane speeding penalty, a drive-through, a stop-and-go — the mod sees none of them. None of them spoils your clean race, and none of them appears anywhere in **Results**.

They still cost you, but only through the place you finish, and only if the game has finished applying them before the mod looks. The classification the mod records is the live one at the moment the race ends. A time penalty the game adds to your race time afterwards, changing the order on its own results screen, arrives too late to be seen. The pre-race screen makes the same point about leaving early: *For a clean result, wait until everyone crosses the line.*

## The tables are keyed by the name the game reports

Championship standings accumulate under the name Automobilista 2 gives the mod for you — your Steam or AMS2 name — not the name on your driver card. The card decides what you read on screen; the game decides what the tables file you under.

When those two stop matching the mod fixes it for you. Rename yourself on the card and the tables move there and then; change your Steam name and they move the first time the mod sees the new one, before anything scores. Either way it merges your rows in every championship table of that career, so you stay one driver instead of becoming two. The log records it: *driver renamed … championship table(s) moved with you.*

Two edges are worth knowing. The merge is a merge: where the old name and the new one both hold a result for the same round, the better one survives and the other is gone, and there is no undo. And what moves is the championship tables — points and positions. Nothing else is rewritten to match.

## Two races you cannot both attend

A round does not only occupy its race day. It holds a block of days around it, and how wide that block is depends on the series: a club or karting round holds the day it runs and nothing else, a regional, GT or stock round holds the eve as well, a top-flight single-seater round holds the whole race weekend, and a round that runs a full day or more holds most of the week around it. Two rounds clash when those blocks touch, so a Saturday round at one circuit can clash with a Sunday round at another.

Same day and same circuit is the exception. Those two clash only if their actual running times overlap, which is what lets a genuine double-header stand. And a memory race never clashes with anything: it is free time.

You are told before it costs you anything. **Race** puts **⚠** on a clashing day and the header counts them, **{n} enrolled · {n} clashes**. Launching one raises **Schedule conflict** — *You already have {series} that day. Racing this will mark that race as a DNF. Continue?* — with **Race anyway** as the button you have to press yourself. **Championships** marks the round you gave up as **Clash**, and any other race that day at another circuit turns to **Elsewhere** once you have raced, because the day is spent.

That DNF is not a blank line. In a series you are contracted to, it counts as a round you did not turn up for: your Rating takes the no-show hit, the miss goes on your contract's record, and enough misses tear the contract up before the season ends.

## Clashes are checked against the season you are in, and nothing else

On an offer in **Market**, the **⚠ Calendar conflict** chip — hover it for **Clashes with: …** — compares that series against the seasons you are *already enrolled in*, using this year's calendar and only the rounds still ahead of today.

Deals signed during a transfer window start the next season, and a seat you sign in that window is not enrolled until the year turns. So two offers signed in the same window can clash with each other all season and neither one wears the chip. Late in the year, with most rounds behind you, the check has very little left to compare and the chip goes quiet for the same reason.

The chip is also only drawn on offers you could sign right now. An offer held for a later career level, one you already declined, and one whose rating requirement you do not meet all show nothing.

Until the year turns, read the ⚠ marks on **Race** and **Championships** as the real answer, and treat a second signing in the same window as unchecked.

## Your own Custom AI files

The mod writes its grids into the game's own AI drivers folder, and it does not overwrite yours. For every class it writes, your file is set aside with a backup next to it first, and **Settings** → **Game files** → **Restore originals** puts them all back and deletes ours: *The career mod writes its own AI grids to UserData\CustomAIDrivers, backing up any file you already had… Close AMS2 first; the mod will rewrite its grids next time you play.* Close the game or the button refuses — **Close Automobilista 2 first — its files are in use while the game runs.** — and when it runs it reports what it did: **Done — {n} of your files restored, {n} mod files removed.**

Classes the mod never races are never touched. For a class it does race, though, your file is not the one running while the mod's grid is in place: the two cannot both be the field. Restoring gives it back, and the mod writes its own again the next time you play, so this is a swap, not a merge.

If setting your file aside fails — the file locked by something, a permissions problem, a full disk — the mod writes nothing for that class rather than risk your file. You race that round against the game's own drivers instead of ours.

One class of round runs generic drivers for a different reason. Low-downforce circuits like Monza and Le Mans, and the ovals, put the cars in another bodywork kit, and AMS2 then looks the grid up under a different class name. Every variant we know of is covered; if one is not, the mod says so on track and names the class in the log so it can be added. [[Rivals-And-Grids]] has that check in full.

## Single player only

Everything the mod does is single-player. It writes your race into Automobilista 2's own Custom Race, watches it, and reads the result back. There is no co-op, no shared career, no online lobby, and nothing in the design that leans that way.

Going online after a career session is a clean break rather than a mode switch, and the game says so on the pre-race screen: *Racing online next? Close the app and restart the game first.* That takes the mod's file back out of your game folder, which is what an online session should have.

## REP in the corner is your Rating

The top right corner of the app, under your name, shows **REP** followed by a four-digit number. That number is your **Rating**, not your reputation points. The label is in the wrong place. It will be corrected.

Until then, read that corner as your Rating. Your reputation points are the two- or three-digit number in **Market**, under **REPUTATION**. They are two different numbers that move for different reasons, and [[Glossary]] separates them properly.

## If something looks wrong

- **"I launched AMS2 myself and the app never linked"** - the game reads the mod's file only at startup, and the file is only in your folder while the app is open. Press **Play** and let the app do it.
- **"I want to launch in VR without opening the app first"** - not possible. The link is made before the game starts, in flat and in VR alike.
- **"Borderless costs me frames and I want fullscreen"** - there is no fullscreen mode. Try **Settings** → **Performance** → **Most cars on track** instead.
- **"The game hitches every few seconds while the app is attached"** - **View log** in **Settings** → **Support** names which part of the mod is taking too long on those frames. In VR, check that Shared Memory is really on: with it off the headset panel keeps mirroring all race instead of retracting.
- **"AMS2 freezes for a minute when I press Race"** - **Low RAM (experimental)**, bottom left of the **Play** screen. It applies the next time you launch the game.
- **"My motion compensation stops working when the app launches the game"** - it needs AMS2's OpenXR mode, which only Steam's picker offers. Set the runtime to **Choose in Steam**, and expect the headset panel to stay off on that route.
- **"I got a pit-lane penalty and the app acted like nothing happened"** - it does not read penalties. Your clean race is judged on contact, invalidated laps, black flags and damage; the penalty reaches the mod only through the position you finish in.
- **"I finished ahead of someone and the app has us the other way round"** - the mod records the live classification at the end of the race, so a time penalty added after the flag is not in it.
- **"I changed my name and the standings count me twice"** - renaming the card merges them there and then; a Steam rename merges the next time the mod sees it. If both names scored in the same round, only the better result survives the merge.
- **"I raced and another series went DNF"** - their occupied days overlapped. The **Schedule conflict** dialog says so before you launch, and **Race anyway** is the button that accepts it.
- **"The two races were on different days and one still went DNF"** - a big weekend holds the days around it, not only its own. The ⚠ marks on **Race** show the days a round actually takes.
- **"The other race that day now says Elsewhere"** - you already raced somewhere else that day. One race per day, unless it is the same circuit at a time that does not overlap.
- **"I signed two deals and they clash all season, and nothing warned me"** - the clash chip on an offer only looks at seasons you are already enrolled in. A second signing in the same window is unchecked until the year turns.
- **"Will the app delete my own AI driver files?"** - no. They are backed up per class and **Settings** → **Game files** → **Restore originals** hands them back.
- **"I restored my files and the mod's grids came back"** - they are rewritten the next time you play. Restoring is not an off switch.
- **"Is there co-op or multiplayer?"** - no, and none is planned.
- **"The corner says REP but the number looks like my rating"** - it is your Rating. The label is wrong and will be fixed.

## See also

- [[Linking-With-AMS2]]
- [[Required-AMS2-Settings]]
- [[Requirements-And-Compatibility]]
- [[Playing-In-VR]]
- [[VR-Troubleshooting]]
- [[Rivals-And-Grids]]
- [[The-Clock-And-The-Calendar]]
- [[Special-Events]]
- [[Glossary]]
- [[Troubleshooting]]
- [[Reporting-A-Bug]]

---

**English** · [Español](ES-Known-Limitations) · [Português](PT-Known-Limitations) · [Italiano](IT-Known-Limitations) · [Deutsch](DE-Known-Limitations) · [Français](FR-Known-Limitations) · [Русский](RU-Known-Limitations) · [한국어](KO-Known-Limitations)

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._

_This wiki is regenerated from the app itself; edits made here are overwritten._
