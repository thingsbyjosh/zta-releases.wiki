# Troubleshooting

The problems people actually report, what each one is, and what to do about it. Where another page covers something in full, this one names it and sends you there.

## Start with the log

**Settings** → **Support** → **View log** opens `%LOCALAPPDATA%\ZeroToApex\logs`. Two files live in there, `zta_support.log` and `zta_engine.log`, and a report wants both.

Everything is in them: every launch attempt, every folder found or missing at startup, every race settled, every purchase, every difficulty change, and every command the app sent that the game refused, with the reason written out. A line goes in when you open the calibration race, the card shop, an event pre-race, driver creation, a negotiation, your results or the season rollover, so a failure can be placed in the flow. Errors inside the app go in too, up to thirty a session, and past that the log says it has stopped recording them. A photo that will not load leaves the exact path that failed.

Read it before you write anything. Several failures name their own fix in it, in plain English: which livery pack threw your grid away, which program is sitting on the game's renderer, which race settings did not land. Half of this page ends in "read the log" because the log knows causes the screen cannot show. [[Reporting-A-Bug]] covers what else to send.

Note the folder path. It is the one that matters on the days the app never gets far enough to reach **Settings**.

## The app itself

**Something went wrong** — *The app hit an unexpected error. It has been recorded in the support log (Settings, Support section). Restarting usually fixes it.* — with a **Restart the app** button. That is one screen that failed to draw, caught so the app does not go white and silent instead. On a very early failure the text appears in English even with the app set to Spanish.

An app that **closes itself with no error box at all**, at the same point every time, is a different animal, and driver creation is where it gets reported. That one is not solved. What is solved is the silence: when the app's native side dies it writes the full technical detail to `app_panic.log` in the logs folder and leaves a pointer in the support log on the way down. If this is you, run the current build once, let it close, and send that file. It is the whole investigation.

The window reopens where you left it, on the monitor you left it on, at the size you left it, and falls back to a connected monitor if that one is gone. So an app that "did not open" is occasionally an app that opened on a screen you were not looking at.

## Getting into the game

The link is made by **Play** and nothing else. [[Linking-With-AMS2]] has the full sequence. These are the five ways it goes wrong.

**AMS2 didn't start in time.** The app waits about two minutes for the game to appear. Antivirus is not the cause of this one — antivirus gives you a different panel, below. Steam updating, a shader rebuild after an AMS2 patch, a cold slow disk, or Steam's own launch picker sitting open waiting for an answer are the causes. The message is not the end of the attempt either: the app keeps listening, so if the game is still loading, leave it alone and the app opens by itself when the game answers.

**It sits on Connecting…, or says it is not connected.** The link is a conversation, and it can be slow, refused, or already taken. Slow is the common one. **AMS2 is running but not linked to the app. Press Link to attach.** appears after a handful of seconds without an answer, and Automobilista 2 takes far longer than that to reach its main menu, so seeing that message over the game's loading screens means nothing is wrong. In VR the engine can take around fifteen seconds longer still. Leave it: the app comes to the front the moment the game answers, and it reconnects on its own if the link drops later. Only treat it as real when AMS2 has been sitting at its own main menu for a while.

Refused has one cause worth knowing: only one copy of the game can hold the link. A second Automobilista 2 already running with the mod occupies it, and the new one has nothing to talk to. Close every copy and press **Play** once. Reopening or reloading the app is safe by contrast — the fresh connection replaces the old one instead of queueing behind it — and each connection is written to the support log as it is made.

**AMS2 bridge could not start.** Security software took the mod's files. The panel lists three steps in order: **Open Windows Security > Virus & threat protection > Protection history and check whether Zero to Apex was quarantined.**, **Reinstall only from the official GitHub release, then verify the release SHA-256.**, and **If it was blocked, submit the file to your security provider as a false positive.** The line above them names what was missing — **The required Zero to Apex DLL is missing.**, **The Zero to Apex DLL is invalid or damaged.**, **Windows denied access while the AMS2 bridge was starting.**, and a dozen more. Copy that line into your report; it is the difference between a deleted file and a permissions problem. The next section covers the exclusions.

**AMS2 version not supported.** Your game patched and the mod has not caught up. **Check for a mod update** is normally the answer. **Continue anyway (at your own risk)** plays regardless, and if the mod cannot attach to that build you land in the app with **Safe mode: this AMS2 build is not supported; game actions are disabled.**

**Nothing links with three screens.** Triple screens are supported. When the mod walks the game's menus it measures the band the game actually draws its menu in, so black sides and unusual aspect ratios are handled, and it remembers what it measured for next time. What catches triple-screen rigs is the setting behind it: they are usually left in a full-screen mode, and the wizard's **Display requirement** step will not go green until it reads borderless. **Fix it for me** sets it with the game closed, keeping a copy of your display configuration first. See [[Required-AMS2-Settings]].

## Antivirus: is it safe, and what do I exclude

Two things about this app invite a detection, and neither is a verdict on what is inside it. Its files are brand new on every release and almost nobody has run them yet, which is enough on its own for a scanner that scores by reputation. And to get into the game it puts a file called `dinput8.dll` into your Automobilista 2 folder before launching — a mod folder writing into a game folder, which is exactly the shape a scanner is built to notice. Verdicts also move without anybody touching the code, so a version that came back clean can be flagged a month later by one engine and by no other.

Check before you exclude. Read **Protection History** in Windows Security to see what was taken and what it was called, then check the installer's SHA-256 against the list published with that release. If the hash does not match, delete it and download again from the official release page — that is the check that tells you nobody swapped the file on the way to you. If it does match, report the detection to your vendor as a false positive, and send us the exact wording and the engine's name.

Only then is an exception worth making, and three folders cover everything the app touches:

| Folder | What is in it |
|---|---|
| The folder you installed the app into | The app and the files it ships with |
| `%LOCALAPPDATA%\ZeroToApex` | Your careers, settings, generated images and logs |
| Your Automobilista 2 folder | The one extra file that sits there while you play, and the AI grids |

Exclude those folders, not a whole drive. Restore anything already sitting in quarantine before you launch, because a file that was quarantined and then partly put back is the usual cause of the damaged-extraction-tool error below. [[Installing]] has the rest.

## The first run image step

**Generation failed:** with a reason after it. Three of those reasons are named, and each needs its own fix.

| What it says | What to do |
|---|---|
| **The extraction tool needs the .NET Runtime for 64-bit Windows** | Install the .NET Runtime, taking the x64 build, then **Retry**. |
| **Not enough temporary disk space (~10 GB needed during generation).** | Free space on the drive Windows keeps temporary files on — usually your Windows drive, not the one holding the game. |
| **The extraction tool that ships with the app (PCarsTools.exe) is damaged, so it cannot start.** | Reinstall and allow the install folder in your antivirus. An interrupted install or a quarantined file does this. |

None of it is fatal. You can skip the step and play on placeholder photos, and **Settings** → **Game assets** → **Regenerate** does the job later. It keeps what already exists and makes only what is missing, so a retry is not another three to six minutes.

## While the race is being set up

Pressing **Race** or **Rent** hands the game over to the mod for a few seconds. **Hands off for a few seconds** says why: *We're about to walk through Automobilista 2's menus and write your race into Custom Race. The game can't tell our clicks from yours while that happens, so give us a few seconds.* It also asks for the two things that actually break a setup: **Don't touch the mouse, keyboard or wheel until you see ALL SET on screen. One click of yours lands in the same menu and undoes what we just wrote.** and **Don't Alt+Tab by hand either. The app steps aside on its own and comes back when the race is over.**

That notice has a countdown and a **Continue** button, and it fires the race by itself when the countdown ends. **It never blocks.** So if you are sitting looking at it, the launch already went out and what is stalled is behind it, in the game: check AMS2 is really running, then read the next two paragraphs. **Don't show this again** turns the notice off permanently and **Settings** → **Pre-race reminder** turns it back on.

**Setting up your race…** is the cover the mod draws in the game while it writes. It used to be able to sit there a long time — a few seconds on a roomy machine, minutes on a memory-tight one — because the mod searched the game's whole memory for the containers your settings live in, on the very thread the game needs to keep drawing. Underneath, everything carried on: the settings applied and the race started, you just could not see it. That search is gone; the mod takes those containers from the game as it builds each race. On an older build, **Low RAM (experimental)** at the bottom of the **Play** screen is the same cure and applies from the next launch: *Turn ON if AMS2 freezes for a long time (and its RAM shoots up) when you hit Race.*

When the cover lifts, the pill above it tells you how it went. Read it rather than glance at it.

| Pill | What it means |
|---|---|
| **ALL SET** | *Your race is configured. Some of it will not show here until the race loads, so do not worry if something looks wrong: leave it and hit Start.* Take that literally. Several values do not appear on the Custom Race screen until the race loads, and "correcting" them by hand is how a good race becomes a bad one. |
| **CHECK THE SETUP** | *We could not apply everything. Check this before hitting Start:* followed by the groups that did not land — **RACE**, **RIVALS**, **AI DIFFICULTY**, **WEATHER**, **START TIME**, **START**, **PIT RULES**, **PRACTICE / QUALI**, **CAR**, **TRACK**. **CAR** or **TRACK** on that line means the race is not the one your calendar says it is, and that one is worth backing out of. |
| **SHARED MEMORY OFF** | *This race will NOT be scored: the mod cannot see it start or finish.* This beats the other two, because it is the only one that makes the whole race pointless. The fix comes with it: *AMS2 > Options > System > Shared Memory = "Project CARS 2", then restart the game*. |

Three things make settings land only halfway, and all three feel like the mod misbehaving.

**A preset active in your game.** A preset filters the track list and writes its own rules into the same Custom Race screen the mod writes into. With one on, the location list is short and two extra buttons sit under the track photo. Turn the preset filter off before you launch from the app. This is the first thing to check when a race comes up with a rule or a circuit you did not choose, and it compounds with any field set to **Inherited** in **Settings** → **Race setup**, which by design leaves whatever Custom Race was last set to — preset leftovers included.

**Changing things by hand in the game between launches.** If you picked another car or circuit yourself, or opened the opponents editor, the next automated setup used to be able to write into a place the game never reads: every check green, the screen still showing your manual picks, and the wrong combination loading. The mod now notices that a manual change happened and takes the long way round instead of the shortcut. Backing out of the game's race screen and applying the same race again also used to produce a false **CHECK THE SETUP**; that is gone too.

**A VR launch with the desktop window out of sight.** The mod drives the game's desktop window. Minimised, hidden or never drawn, the writes land halfway. Keep the AMS2 mirror on screen while the setup runs. [[VR-Troubleshooting]] has the rest.

One warning is not a warning at all: on a multiclass weekend the game takes over how rivals are split between the classes, so **RIVALS** is expected to read back differently. The log says so in one calm line rather than raising the alarm.

## Stutter, freezes and frames

A locked-up AMS2 window while the app works behind it is the memory search above. That is the big one, and it is fixed.

Cyclic micro-stutter *while the app is running*, gone the moment it is not, has had three separate causes and all three are closed. The market board was being rebuilt from scratch every time the app refreshed its state — roughly once a second and a half, on the game's own thread, for a whole race — purely to count a badge. The automatic menu navigation kept trying to reach the Custom Race screen after the race was already live. And a hook that failed to install was retried inside the game's render loop, which could halve your frame rate outright.

In VR the cause is usually the headset panel. With the panel put away, the app was still being captured and copied frame after frame for nobody; on Oculus, a capture that could not start was retried every second on the headset's render thread; and a stale copy of the game's shared data left the panel deployed for a whole race, submitting a window no one could see. All three are fixed, and the panel now follows the truth: away when the session starts, back when you return to the menu.

Stutter that arrives alongside **other sim utilities** is a different problem, and the log is the way in. Anything that wraps the game's renderer — capture and streaming overlays, NVIDIA's Smooth Motion, NVIDIA App overrides — competes with the mod's in-game panel. When the mod finds that wrapping at startup it writes the fix into the support log by name, down to the exact switch: *NVIDIA App > Graphics > Automobilista 2 > Smooth Motion OFF, then restart the game*. The same wrapping is what makes the loading cover and the pill never appear at all, so a race that seems to set itself up with no cover and no pill is the same finding.

If your machine simply cannot move a full grid, that is not a bug and there is a setting for it: **Settings** → **Performance** → **Most cars on track**, with **No limit**, **32**, **24**, **20** and **16**. *Bigger grids are trimmed to this number. Smaller ones are left alone, and a multiclass weekend shares the limit between its classes.* It applies from the next launch, and the amber line after you change it says so: **New limit saved. AMS2 reads it when it starts — if the game is open right now, restart it to race with this limit.**

## The race did not count

Two rules explain most of these.

**A race is scored through Shared Memory.** With it off the mod never sees the session start and never sees you cross the line, so there is no result, no prize money, no XP and no championship points. You still drove it; it just does not exist. The app says so in an orange banner, **Shared Memory disabled in AMS2** — *Without it the mod can't read results or settle your races. Enable it in AMS2: Options → System → Shared Memory = "Project CARS 2", then restart the game.* — and the game says so in the pill before you press Start. See [[Required-AMS2-Settings]].

**Results wait for you to leave the race.** Crossing the line does not open **Results**; leaving the session does. While you drive, the app shows **Race launched** with **Waiting for the race to finish…**. Quit to the AMS2 main menu and the app comes to the front with your result. Two things skip that wait: a simulated race, which has no session to leave, and a game that has stopped answering, where the app gives it a few seconds and opens the result anyway rather than ask you to exit a race that no longer exists.

**The race that ends has to be the race that launched.** The mod checks the circuit and the class of the session that is finishing against the ones it wrote. If you changed either in the game's own menus after the setup ran, that is a different race, and it is deliberately not scored — no result, no round consumed, nothing written to your career. The log names both sides of the mismatch when it happens.

There is also a rarer failure worth naming, because it produced the "it happens to me every so often" report: the game restarts an internal counter when it changes session, and the mod used that counter to know whether it had caught a half-written frame. Land on the wrong side of that restart and every single read was refused, in silence, for the rest of the race — a race won and nothing recorded. That is fixed.

**The calibration race keeps being asked for.** Its gate clears when the race settles, so everything above applies to it. On top of that, the leader has to cross the line. [[The-Calibration-Race]] has the detail.

**The result came out wrong after you went back to the pits.** Retiring to the garage is a retirement: AMS2 marks you retired, the mod records a **DNF**, and you get no points rather than the position you were running in. If you are done early and want the race settled honestly, use the game's own **Simulate to end** before you leave the session — that is what the loading tip *Finished early? Press 'Simulate to end' to settle the race* is for. If you walk out while the race is still running, the mod settles from the picture it was holding, and it refreshes that picture right up to the moment you leave, so what gets written is the latest classification it saw rather than the instant you climbed out. A related oddity is fixed: at the finish line AMS2 swings its camera onto another car, and the result could be read off whoever the camera had landed on — someone else's position, someone else's best lap, a DNF that was not yours. Your row is now found by your own name. [[Reading-Your-Results]] covers what the settle can and cannot see.

**You win everything without driving.** That is **Race simulation (debug)**, doing exactly what it says: *races don't launch in the game; the mod generates the result (mostly podiums, can fail) to test career progression*. Look for **Race simulation: ON** on the **Play** screen or the **SIM** chip; the same switch is in **Settings**. Turn it off and the next race launches for real.

## Numbers that read wrong

**REP in the top right corner is not your reputation.** Under your name the app prints **REP** followed by a four-digit number, and that number is your **Rating**. The label is in the wrong place. It will be corrected; until then, read that corner as your Rating. Your reputation points are the two- or three-digit number in **Market**, under **REPUTATION**. The same mislabel is on every offer, where **REPUTATION REQUIRED** is a figure on the Rating scale — compare it against the corner, not against the **REPUTATION** panel. [[Glossary]] lays the two numbers side by side.

**P0 and 0 points on a championship you are enrolled in.** Not a wiped season. **MY CHAMPIONSHIPS** prints your place in the series table, and you are not in that table until a round of it settles, so a series you have joined but not yet raced reads as a zero. It fills in with your first settled round; if you have raced one and it still reads zero, that round did not settle and the section above is where to look. Every table is cleared at the year change by design — last season's finish is filed, not lost.

**Charged damage on a car you never raced.** Two different things do that, and [[Money]] separates them. The **Insurance premium** at **Season end** is billed for every contract you hold when the year turns, including one signed in the transfer window for a season that has not started, so it can arrive before that seat's first round. Damage from an attempt you restarted is a different matter and is not charged any more: the repair bill is measured from a fresh baseline taken on each start line, so only the race that counts gets billed and a clean final run counts as clean.

**Every race is longer than the fuel tank.** That was a real fault: the multiplier measured against a fixed yardstick instead of against the race you were actually running, so a fourteen-lap race asked for twenty-one laps of fuel. It now follows your distance choice alone and can never ask for more than one tank.

**The calibration race has fuel for one lap.** Same fault, same fix. The calibration is a fixed short race that always runs its full distance, so nothing is scaled for it. If you still see it, set **Fuel usage** to **Off** under **Settings** → **Race setup** → **Auto race multipliers**.

**Tyres never wear.** With **Tyre wear** on **On**, *full distance stays at x1, shorter ones scale up to x5*, so a full-length race runs authentic wear and a short one is raised to match. Tyres staying green all race means the switch is **Off** and your own Automobilista 2 setting is what is running. Either way your global setting is put back after each race. [[Weather-And-Race-Format]] has the preview line that tells you both axes before you launch.

## The grid on track

Automobilista 2 attaches each AI driver to a car by the name of the livery. If that name does not match a livery actually installed, the game throws away that car's whole entry and puts one of its own drivers in it with default skills — no error, no warning, and all you notice is that the AI feels odd and the names are strangers. The mod compares the real grid against what it wrote, every race, and writes the cause and the fix into the support log when too few of the cars it can judge are ours. It stays quiet on a short grid or a single generic filler, which are both normal.

| Symptom | What it is |
|---|---|
| The names in the race are not the ones the app shows | The game is racing the grid it read when it started. AMS2 only reads grids at launch. The banner **The grids on track are out of date** offers **Restart AMS2 now** and does it for you. |
| The whole field is the game's own anonymous drivers | The grid was discarded. Usually a livery pack that renamed the paints our grid points at. Remove or disable it, or regenerate the grids from **Settings**, then restart the game. The log lists the drivers it did not recognise. |
| Only certain circuits do it — Monza, Le Mans, the ovals | Those tracks run a different aero kit and the game looks the grid up under another class name. This is a different finding from the one above and the log says so outright, because sending you off to uninstall skins that had nothing to do with it was the old mistake. The grid is written for every variant we know; if one slips through, the log prints the class name to report. |
| The same driver appears twice, with a number after the name | A class the career never runs has no championship field behind it, so its grid repeats a short cast across the liveries and numbers them to keep the names unique. On a career class each person appears once, and standings score a driver once per round, their best result, however many times a grid lists them. |
| A rival shows an identifier instead of a name — a short prefix and a long number | A driver the world invented at a rollover whose name failed to build, so it turns up from your second season on. Worth reporting with the season and the series. |

[[Rivals-And-Grids]] explains where each field comes from and why grid size is pinned.

## Buttons that do nothing

**The accept button on an offer.** Signing runs through a set of checks and a refused one is named on screen: **You already have a contract with this series for that season**, **Your exclusive contract blocks signing for that season**, **You can't cover this seat's buy-in**, **You need this championship's superlicense first**, **The signing window is closed**, **This offer is no longer available**, **The deal fell through — refresh the market and try again**, **Could not complete the action — refresh and try again**. The last two are the ones with no single named cause: go back to **Market** and open the offer again. See [[Offers]] and [[Market]].

**Cancelling one contract out of several.** There is no single button that ends them all, on purpose. Every contract card carries its own **Terminate contract**, in **Paddock** → **MY CONTRACTS**. If the whole tab is missing, the header reads **DECISION WEEK** and it comes back when that week ends. See [[Contracts]].

**Calendar rounds that refuse the click.** Fourteen championships — Formula One, WEC, IMSA GTP, Indycar and the works-era GT and prototype grids — are closed grids you cannot enter on your own, and the calendar used to paint them as available and then refuse in silence. They now say **By invitation**, with the way in: *Closed grid — teams hire from the Market. Sign a contract to race here.* Era-memory rounds of those same classes were caught in that net by mistake and are open again, because a memory's ticket is the car, not a contract. Rounds can also carry **Requires superlicense**, **Requires DLC** or **One race per day**.

**Special events you cannot enter.** An event card is only clickable while it is live, playable and its content installed. Upcoming and finished cards are deliberately not clickable and the chip on them says which. **NEEDS {product}** or **MISSING CONTENT** means the event runs on a track or class you do not own, and once you own it the event opens on its own. A supporter-only event is clickable and takes you to Patreon. One that cannot be built gives you **Couldn't set this event up**. See [[Special-Events]].

**Open event in an invitation mail that did nothing.** That was real. The button looked the event up in the list loaded at startup, and that list was read once, while the fresh copy was still downloading — lose that race and the button was dead for the whole session, with no error anywhere. The list is re-read the moment the download lands, and an event that still cannot be found is written to the support log with what was asked for. Note also that a newly downloaded event does not appear inside an AMS2 that is already running; it is there after you restart the game.

**A skin pack you installed that will not show INSTALLED.** The badge is not about the file you dropped, it is about the paints in your game: it counts how many of the pack's liveries it can actually find. Restart AMS2 first, because the game reads liveries only at startup, and neither the badge nor the real preview appears until you do. If it still refuses, the paints in your game do not carry the names that pack ships, or a second pack for the same car was installed after it — with two packs for one car, only the one matching more paints gets the badge. Having 7-Zip installed only affects unpacking the archive, and the missing-7-Zip case says so outright: **Unpacking the file needs 7-Zip, and it was not found on this PC. Install it and drop the pack again.** See [[Skins]].

## Names and labels that look wrong

**Mail with an internal track name.** Post-race mail, **Times** and the race log used to print the location and the variant glued together — "Silverstone Silverstone_Intl_2019". They join properly now, so you get the readable name. Entries already written into an old career keep the old text.

**A class filed under the wrong discipline.** The discipline is what groups series into families and colours them in **Race** and **Tree**. It is worked out from the series where that works and stated outright where the guess was wrong, and a batch of series that used to fall through to single-seater — touring cups, entry-level ladders, GT one-makes, prototypes — are named explicitly now. Kartcross is rallycross, the Caterhams are the entry ladder, and both match everywhere. If one still lands in the wrong family, report the series name. See [[Series-And-Eras]].

**Memories saying you had several fathers.** Fixed. **Memories** works out each era's place in your family tree from the birth year on your driver card, and two eras that fell in the same generation were both being called your father. Only the most recent decade of a generation is the direct line now — father, grandfather, great-grandfather — and the rest of that generation are your uncles and great-uncles, so the tree reads as one family. A different birth year on your card moves the whole tree, which is intended, not a bug. See [[Memories]].

## Wheels, pads and input

**Your wheel stopped working in the game.** Start here, because it is almost always the same thing. The mod gets into Automobilista 2 through a file it puts next to the game's executable before launching, and that file is `dinput8.dll` — the very Windows library the game uses to read wheels and pedals. Ours hands every call straight through to Windows' own copy, so input passes untouched, but a stale or damaged copy of that file is a wheel that has gone dead.

Three facts make the fix obvious:

- The app takes that file back out when you close it, Alt+F4 included, and clears a leftover on its next start if it was killed rather than closed. Windows will not delete a file the game has open, so if AMS2 is still running the app waits for it to quit; if the game outlasts that wait, the next app start does it.
- Pressing **Play** writes a fresh copy every time. An AMS2 update that deletes it puts nothing at risk — the next **Play** puts it back.
- Launching AMS2 straight from Steam, with the app closed and that file gone, is your plain unmodded game. That is the test for whether the mod is involved at all.

So: close AMS2, then open and close the app once, then start AMS2 from Steam and check the wheel. If it works, launch through **Play** again. If the file is still sitting in the game folder with the app closed, delete it by hand. And if you already had a `dinput8.dll` of your own from another mod, ours never overwrites it: yours is moved aside under the same name with `.ztobak` on the end and put back when ours goes — but while ours is in place, that other mod is the one not loading. [[Updating-And-Uninstalling]] lists everything the mod writes into your game folder and who takes each one back.

**Your wheel is not listed in the app.** That is a different thing entirely, and it is not a fault. **Settings** → **Controller / wheel** shows what the app can see, and a device reads as absent until you touch it: **No device detected yet. Press a button on your controller or wheel with this window in front: the browser does not reveal a device until you do.** Press something with the app focused and it appears, with the button or axis you are pressing shown live as **Button** or **Axis** and a number. Mappings are kept per device, so a rig with a wheel, a pad and a button box holds three separate ones and **Reset to defaults** undoes only the one you are looking at. A wheel's D-pad arrives as an axis and is accepted as one. See [[Navigating-Without-A-Mouse]].

**One more input rule, for the setup itself.** While **Setting up your race…** is on screen the game cannot tell your clicks from the mod's, and a nudge of the wheel lands in the same menu. That is what **Don't touch the mouse, keyboard or wheel until you see ALL SET on screen.** is asking for.

## If something looks wrong

- **"It says AMS2 didn't start in time, and I had the antivirus off and everything"** - antivirus produces the **AMS2 bridge could not start** panel, never a timeout. A timeout is Steam being slow, a launch picker waiting for an answer, or a cancelled launch. Leave the app open; it links itself when the game finally answers.
- **"It sits on Connecting… forever"** - check that AMS2 is really at its own main menu and not behind Steam's launch picker, and that only one copy of the game is open. Two copies means neither one links.
- **"My scanner calls it a virus. Is it safe, and what do I exclude?"** - check the installer's SHA-256 against the release list first, then report the detection to your vendor. If you still want an exception, it is three folders: the install folder, `%LOCALAPPDATA%\ZeroToApex`, and your Automobilista 2 folder.
- **"The game froze on the main menu for minutes when I pressed Race"** - the memory search behind **Setting up your race…**. It is gone. On an older build, turn on **Low RAM (experimental)** and relaunch.
- **"I'm stuck on the hands-off screen"** - that notice never blocks: it counts down and fires the race itself, and **Continue** skips it. What is stalled is the launch behind it. Check AMS2 is running and read the support log.
- **"The pill says CHECK THE SETUP"** - read the second line, which names the groups that did not land. A preset left active in the game, a manual change you made in its menus, or a hidden desktop window in VR are the three usual reasons.
- **"There was no cover and no pill at all"** - something is wrapping the game's renderer. The support log names it, and for NVIDIA's Smooth Motion it names the switch too.
- **"I won and nothing was recorded"** - Shared Memory. The pill before the start would have read **SHARED MEMORY OFF**. Set it in AMS2 and restart the game.
- **"The app is still waiting and I finished ages ago"** - crossing the line is not leaving the session. Quit out to the AMS2 main menu and the app comes to the front with your result.
- **"I went back to the pits and it wrote a DNF"** - retiring to the garage is a retirement. Use **Simulate to end** instead when you want to finish early.
- **"My championship shows P0"** - you have not settled a round in that series yet. It is not a lost season.
- **"REP in the corner is four digits and my reputation is not"** - that corner is your Rating. The label is wrong and will be corrected.
- **"I keep winning without driving"** - **Race simulation (debug)** is on. Turn it off on the **Play** screen or in **Settings**.
- **"The AI is behaving oddly and I don't recognise the names"** - restart AMS2 from the app first, since grids are read only at launch. If it persists, the grid was thrown away and the support log names why.
- **"A championship round will not open"** - look for **By invitation**, **Requires superlicense**, **Requires DLC** or **One race per day** on it.
- **"The app closes itself with no error"** - run the current build once, let it close, and send `app_panic.log` from the logs folder with your report.
- **"My wheel died in the game after an update"** - close AMS2, open and close the app once so it clears the file it puts in the game folder, then try the game straight from Steam.
- **"My wheel is not listed in Settings"** - press a button on it with the app window in front. Nothing appears before you do.
- **"I want to race online next"** - close the app and restart the game first. The loading tips say the same.

## See also

- [[Reporting-A-Bug]]
- [[Linking-With-AMS2]]
- [[Requirements-And-Compatibility]]
- [[Required-AMS2-Settings]]
- [[Installing]]
- [[Updating-And-Uninstalling]]
- [[Reading-Your-Results]]
- [[Rivals-And-Grids]]
- [[Weather-And-Race-Format]]
- [[The-Calibration-Race]]
- [[Money]]
- [[Special-Events]]
- [[Skins]]
- [[Memories]]
- [[Navigating-Without-A-Mouse]]
- [[VR-Troubleshooting]]
- [[Known-Limitations]]
- [[Glossary]]

---

**English** · [Español](ES-Troubleshooting) · [Português](PT-Troubleshooting) · [Italiano](IT-Troubleshooting) · [Deutsch](DE-Troubleshooting) · [Français](FR-Troubleshooting) · [Русский](RU-Troubleshooting) · [한국어](KO-Troubleshooting)

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._

_This wiki is regenerated from the app itself; edits made here are overwritten._
