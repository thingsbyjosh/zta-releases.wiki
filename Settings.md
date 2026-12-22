# Settings

The screen behind the gear: how hard the AI is, what gets written into each race, which careers exist, and everything the app remembers about your PC.

## Getting there

**Settings** is the gear icon next to your credits, not a tab in the row, and it only exists while the app is linked to Automobilista 2. Before that there is only the Play screen, so a control you cannot find may simply be one screen back — see [[Linking-With-AMS2]].

The screen is one long scrolling column, headed **SETTINGS** with the kicker **Difficulty** and the line *Sets the overall challenge*. There is no save button anywhere on it: every button writes the moment you press it.

## The blocks, in order

| Block | What it decides | Belongs to |
|---|---|---|
| **Difficulty** | The AI level your races run at | the career |
| **AI aggression** | How hard rivals attack and defend | the career |
| **Race setup** | What the mod writes into Custom Race for each race | the career |
| **Share race data** | Whether your race results leave your PC | the career |
| **App preferences** | Focus, launch mode, launch arguments, interface size, simulation, tutorial | the install |
| **Driver profile** | Your name, sex, nationality, date of birth | the career |
| **Profiles** | Your three careers | — |
| **Content & DLC** | Which packs the mod plays as if you owned | the install |
| **Controller / wheel** | Moving around the app without a mouse | the install |
| **Performance** | **Most cars on track** | the install |
| **Game assets** | Car photos and track maps | the install |
| **Support** | **View log** | — |
| **Updates** | Your version, and installing the next one | — |
| **Account** | Your Patreon link | the install |

Anything marked *career* is part of the save, so your three careers can each have their own. Anything marked *install* is shared by all of them and survives deleting every career you have. [[Where-Your-Save-Lives]] shows which file each one lands in.

Two blocks can be missing entirely: **Share race data** and **Content & DLC** only appear when the mod running inside the game is as new as the app. If you updated the app but AMS2 still has an older build loaded, close the game and launch it again.

## Difficulty

Six cards — **Easy**, **Medium**, **Hard**, **Extreme**, **Adaptive** and **Fixed** — and you pick one. The selected card grows what it needs: **Adaptive** grows a **Manual trim** with minus and plus buttons and a **See more** link, **Fixed** grows a slider. Both show the AI number in large type beside a `/ 120`.

Hovering that number on **Adaptive** opens **BY CATEGORY**, a row per category. **See more** opens **Difficulty by category**, a side panel with the 70 to 120 rail, a padlock on every row and a **Lock all** switch at the top. Escape or a click outside closes it.

The whole of that block is [[Difficulty-And-Adaptive-AI]]: which mode lands where, what a race teaches the adaptive mode, and what a lock does and does not freeze.

The card descriptions mention assists, damage and penalties. Ignore that part: the mod never writes them, in any mode. They stay exactly where you set them in AMS2's own options.

## AI aggression

Five buttons: **Auto**, **Low**, **Medium**, **High** and **Max**, under the line *How hard rivals attack and defend*.

**Auto** never goes above **Medium**, at any level of the ladder, and that is deliberate: above **Medium** the game replaces each rival's own character with a single value for the whole field, and the grid stops behaving like a grid of individuals. Superlicense Tests are the exception, and the app says so — *gate qualifiers always run at maximum*. The reasoning is on [[Difficulty-And-Adaptive-AI]].

## Race setup

A single row with an **Open** button that takes over the screen. Inside are four blocks: **Auto or Inherited** field by field (**Start time**, **Time progression**, **Start type**, **Pit rules**, **AI difficulty**, **Practice & qualifying**), **Auto race multipliers** for tyre wear and fuel, **Safety car / Full Course Yellow** as **On**, **Off** or **Inherited**, and **Weather** with its **Weather source** and the picture grid of weather you allow. **← SETTINGS** at the top left brings you back.

Everything in there is [[Weather-And-Race-Format]]. The line worth carrying away is the note under the first block: *Applies to calendar races. The calibration race, contract trials and special events always use their own setup. Inherited means the game keeps whatever that field was last set to in Custom Race.*

### Career pace

Under the **Race setup** row sits **Career pace**: **Easy**, **Normal** or **Hard**, with a percentage. You pick it when you create the career and can change it here whenever you want; it applies from your next result.

What it does is written beside it: *Scales the money, REP and XP you earn. You can change it in Settings whenever you want; what you already earned stays as it is. It does not change the AI on track: that one tunes itself to your pace.*

The REP in that sentence is your reputation points, shown on **Results**. The four-digit number under your name, labelled **RATING**, is a different thing. [[Glossary]] sets out both.

## Share race data

Two buttons, **On** and **Off**, on the row **Send race data**: *Class, track, launch settings, result and lap times of each race. Never your name or anything about your PC.*

This is the same question the app asked once, before your first **Play**. Changing it here is changing that answer. Turn it off and races that were queued waiting for a connection are deleted instead of sent; leave it on and a race you ran offline goes out by itself when the connection comes back.

## App preferences

These rows are remembered between sessions and shared by every career. **Launch arguments** lets you pass your own arguments to AMS2 when the app launches it, for example `-vrnomirror`; they apply to flat screen launches, and VR and the Steam dialog ignore them.

| Row | Options | What changes |
|---|---|---|
| **Auto-switch focus** | **Automatic** / **Manual** | Whether AMS2 is brought to the front when a race starts and the app returns when it ends. On **Manual** you drive the windows yourself with the buttons at the top right. |
| **Pre-race reminder** | **On** / **Off** | The amber hands-off panel that counts down while the mod walks the game's menus. This is the only place to bring it back after ticking *don't show this again* on the panel itself. |
| **Game launch mode** | **Flat** / **SteamVR** / **Oculus VR** / **Choose in Steam** | How **Play** launches the game. The two VR options are marked **Experimental**. Only applies when the app launches AMS2; if the game is already running, **Play** just links to it. |
| **Interface size** | 90% / 100% / 110% / 125% / 150% | Zooms the content inside the same window. Applies instantly. Ctrl + and Ctrl - do the same thing, and Ctrl 0 returns to 100%. |
| **Race simulation (debug)** | **On** / **Off** | See below. |
| **Interface tutorial** | **Show again** | Replays every guided bubble from zero on every screen. They are remembered per install, so a new career does not replay them by itself. |

**SteamVR** and **Oculus VR** are not two names for the same thing: one launches the game's OpenVR mode and the other its native Meta/Oculus mode, and which suits you depends on how your headset connects. **Choose in Steam** opens Steam's own launch picker, the only route to the game's OpenXR entry. The panel inside the headset, its size, its distance and its confirm key are not here — they live next to the **Play** button. See [[Playing-In-VR]].

### Race simulation (debug)

This is the switch behind results you did not drive.

With it on, pressing **Race** does not launch anything in the game. The mod invents the result in a few seconds — almost always a win or a podium, occasionally mid-field, the tail or a retirement — and settles it through the normal path, so the money, the REP, the XP, the championship points, the standings and the entry in **Times** are all written into your career exactly as a real race would write them. The row's own description says so: *the race is not launched in the game: the mod fabricates the result in a few seconds (almost always a podium, it can fail) so you can test career progress.*

Three things on screen say it is on, and they are there precisely so nobody plays a season without noticing:

- The row itself turns amber, title included.
- An amber **SIM** chip sits in the top bar, left of your credits, on every screen.
- The wait screen after you launch says **Simulating race…** — *Simulation mode is on: no driving needed. The result will be generated in a few seconds.* — instead of the usual one, and the app does not step aside to let the game take the screen.

It exists to test career progression without spending an hour per race. It is off by default, and it is the same switch as the **Race simulation: ON / OFF** button on the Play screen — turning one off turns the other off. The app remembers the choice and pushes it to the game every time it links, which is why a career you switched it on in weeks ago is still simulating today.

Turning it off stops the next race being invented. It does not go back and remove the ones already settled: those sit in the save like any other result, and the championship around them moved too. If you want a clean run, start a new profile.

## Driver profile

One row and an **Edit profile** button, which opens the same card you filled in when you created the driver: name, sex, nationality, date of birth. The nationality field is a search box that takes a country code or the name in English or Spanish.

Editing is not destructive — *Your credits, calendar and career progress are untouched.* A name that already belongs to a driver on the grid is refused, with **That name belongs to a driver on the grid. Pick another one.** See [[Creating-Your-Driver]].

## Profiles

Your careers, up to three, with the note *Multiple careers at once: each profile keeps its own save*.

Each row is a career. The one you are playing carries a dot and **ACTIVE** and has no buttons; the others offer **Switch** and **Delete**. Deleting takes two presses: the first turns the button red and changes it to **Delete forever?**, and only the second one deletes. Leave it a few seconds and it disarms itself, and arming another row disarms the first. There is no undo.

The dashed row at the bottom creates one: a name, then **Career** or **Sandbox**, then **Create**.

- **Career** — *Regular career: you start as a rookie with the full onboarding.*
- **Sandbox** — *Sandbox: everything unlocked from the start plus 10,000,000 CR. No calibration race.* A sandbox career carries a **SANDBOX** badge on its row for the rest of its life.

At three careers the **Create** button greys out and the line under it turns amber: **Max 3 profiles — delete one to add another.**

Switching or creating rewrites the AI grids, so an amber **Restart AMS2** banner appears: *The grids were regenerated for this profile. Restart AMS2 to apply them.* The grids on track are the ones the game read when it started, so until you restart it you are racing the previous career's rivals. **Got it** dismisses the banner. Deleting a career does not raise it: nothing about the grid you are racing has changed.

## Content & DLC

A row with a **Manage** button that opens a list of every AMS2 pack, each tagged **Track pack**, **Car pack** or **Cars & tracks**, and each with three buttons: **Auto**, **On** and **Off**.

**Auto** follows what the mod finds in your installation, and the line under the pack name tells you what that came to — **Detected** or **Not detected**, then **on by detection** or **off by detection**. **On** and **Off** are your own call and stay put through game updates and re-detections.

Turning a pack **Off** makes the whole mod behave as though you did not own it: its cars stop appearing on grids, its series lock, and rounds on its tracks are moved to a substitute circuit. That is what it is for — checking what a friend without that pack sees, or forcing a substitution you prefer. [[DLC-And-Missing-Content]] covers what those substitutions look like from the calendar.

A pack your Steam account does not have carries an amber **Not in your Steam account** and its **On** button cannot be pressed: the mod will not race content the account has not bought. **Off** and **Auto** still work on it.

If the mod has not read the game's catalogs yet, an amber line says so: **Waiting for the game catalog — launch AMS2 once to detect your content.** Ownership takes a few seconds to settle after the game starts, so if the list looks wrong right after launching, close it and press **Manage** again — it re-reads every time you open it.

## Controller / wheel

The subtitle is the summary: *Navigate the app with the D-pad or stick; A to select, B to go back, LB/RB switch tabs.*

**Detected devices** lists what the app actually sees, one row per device, with its button and axis count and the live label of whatever you are pressing right now — **Button 3**, **Axis 9 (-0.71)**. That live column is the diagnostic: if it moves, the device is reaching the app.

An empty list does not mean your controller is broken, and the app says so: *No device detected yet. Press a button on your controller or wheel with this window in front: the browser does not reveal a device until you do.* The counter at the top right of the block reads **No controller** until then, and **Controller connected** afterwards.

**Controller control** **On** / **Off** enables focus navigation. Switch it on and select a device in the list, and eight rebindable actions appear underneath: **Up**, **Down**, **Left**, **Right**, **Select / confirm**, **Back**, **Previous tab**, **Next tab**. Press one and it reads **Press a button…** until you press something on that device; press the same row again to cancel. A wheel's D-pad arrives as an axis and is accepted.

Every device keeps its own bindings and they all work at once, so a wheel and a pad on the same PC do not fight over which is active. A device with bindings of its own is tagged **custom** in the list, and **Reset to defaults** only resets the one you have selected.

The keyboard is separate and always on, switch or no switch: arrow keys move the focus, Enter activates, Escape goes back, and Q and E change tabs. Tabs are deliberately not reachable with the arrows. See [[Navigating-Without-A-Mouse]].

## Performance

One setting: **Most cars on track**, with **No limit**, **32**, **24**, **20** and **16**.

*Bigger grids are trimmed to this number. Smaller ones are left alone, and a multiclass weekend shares the limit between its classes.* It is a setting about your PC rather than about a career, so all three careers share it.

It does not apply in mid-air. The small print reads **Applies the next time you launch the game**, and the moment you change it the line turns amber and spells the trap out: **New limit saved. AMS2 reads it when it starts — if the game is open right now, restart it to race with this limit.** How the grid gets filled up to that number is [[Rivals-And-Grids]].

## Game assets

The car photos and track maps the app shows you are generated from your own AMS2 installation on first run. **Regenerate** runs that again: *Regenerate after an AMS2 update to pick up new cars and tracks. Existing images are kept; only missing ones are created.*

**Do this after updating to AMS2 1.7.0.** Without it the photos of the new cars and tracks do not show. When your photos and game data come from an older AMS2 version, a fixed notice with a **Regenerate** button appears on Home and in **Settings**.

It reports **Generating… 12/340** while it works and finishes with a count of new images, failures and ones that already existed. Two failures explain themselves instead of printing an error code: the extraction step needs the 64-bit .NET Runtime and says where to get it if it is missing, and it tells you to reinstall if the extraction tool that ships with the app has been damaged or quarantined by an antivirus.

## Support

**Activity log**, and a **View log** button that opens `%LOCALAPPDATA%\ZeroToApex\logs` in Explorer. That folder holds the files to attach when you report a problem: races, purchases, difficulty changes, app actions, and the exact path of any image that failed to load.

The button opens the folder even when nothing has been written to it yet. The same **View log** button is on the **Play** screen, for when AMS2 does not link and **Settings** cannot be opened. [[Reporting-A-Bug]] says which file is which and what to send.

## Updates

**Current version:** with your version number, and a button that changes with the state.

| What the line says | What the button is |
|---|---|
| **Checking…** | **Check for updates**, disabled |
| **You are up to date** | **Check for updates** |
| **Version 0.8.3 available** | **Install now** |
| **Downloading… 47%** | **Check for updates**, disabled |
| **Restarting to apply the update…** | **Check for updates**, disabled |
| **Update error:** with the reason | **Check for updates** |

When an update is available, a **What's new** digest opens underneath with one headline per change and a changes counter; **Show the detail** expands the paragraph behind each headline and **Headlines only** folds them again. It is the same summary the app shows you at startup. **Install now** downloads and restarts the app to apply it. See [[Updating-And-Uninstalling]].

## Account

Whether your Patreon is linked, and the button to change that. The line reads one of **Not connected**, **Waiting for Patreon in your browser…**, **Connected · Free** / **Supporter** / **Supporter Plus**, **Session expired — reconnect**, or **Account error:** with the reason in red.

**Connect Patreon** opens Patreon in your browser and the row switches to waiting, with **Cancel** beside it. Once connected the button becomes **Disconnect**. The link is kept between launches, so this is asked once, not every time you open the app.

If you are a patron on a higher tier, 0.8.3 recognises it: **Disconnect** and connect again to refresh your tier. The tier is what decides whether a supporter special event is playable or only a locked teaser, and connecting or disconnecting unlocks or relocks it on the spot, without restarting the app. A session that expires drops you back to **Free** on its own, and the event locks again with it. See [[Special-Events]].

## What is not in Settings

- **The interface language.** It is the flag button in the top bar, with thirteen languages. See [[Helping-With-Your-Language]].
- **The headset panel** — whether it appears, how big, how far, and which key clicks it. Those sit beside the **Play** button, because that is the moment they take effect.
- **Race length.** That is picked per race, on the pre-race screen.
- **Assists, damage and penalties.** The mod never writes them, in any difficulty mode. They stay wherever you set them in AMS2's own options.
- **Low RAM** and **Restore originals**, the button that gives you back your own AI driver files. Both are on the Play screen.

## If something looks wrong

- **"I win everything without driving and the results look fake"** - **Race simulation (debug)** is on. Look for the amber **SIM** chip in the top bar, next to your credits; the switch is in **Settings** → **App preferences**, and there is a copy of it on the Play screen. Turn it off and the next race launches in the game for real. The invented results already in the save stay there.
- **"Every race is a podium and I never touch the wheel"** - same switch. The wait screen says **Simulating race…** instead of asking you to drive; that is the giveaway before the result even arrives.
- **"I cannot find Settings at all"** - the tabs only appear once the app is linked to AMS2. Until then there is only the Play screen.
- **"Share race data and Content & DLC are not on the screen"** - the mod loaded inside the game is older than the app. Close AMS2 and launch it again from **Play**.
- **"My controller says No controller but it works in the game"** - press a button on it with the app window in front. Nothing appears in **Detected devices** until you do.
- **"The eight button rows are not there"** - **Controller control** has to be **On** and a device has to be selected in **Detected devices**: the rows belong to the selected device.
- **"I rebound the buttons and my other wheel lost its settings"** - it did not. Bindings are per device, and **Reset to defaults** only touches the device selected in the list.
- **"I set Most cars on track and the grid is the same size"** - it applies at the next launch. If AMS2 was already open when you changed it, close and reopen the game.
- **"A DLC I own shows Not detected"** - check whether it is on **Auto**, **On** or **Off**. On **Auto** the line under the pack tells you what detection concluded; set it to **On** to overrule it, and that choice survives game updates.
- **"The On button of a pack does nothing"** - the row says **Not in your Steam account**. The mod will not enable content the account does not own; **Off** and **Auto** still work.
- **"I want to change Career pace"** - do it here. It applies from your next result.
- **"I switched profile and the rivals on track are the wrong ones"** - restart AMS2. The amber **Restart AMS2** banner in **Profiles** is telling you exactly that: the game read the grids when it started.
- **"I deleted a career by accident"** - two presses are needed and there is no undo. Only a copy you made yourself of its folder brings it back.
- **"Regenerating the images fails immediately"** - read the message. A missing 64-bit .NET Runtime and a damaged extraction tool both say so and say what to do; anything else goes in the log.
## See also

- [[Difficulty-And-Adaptive-AI]]
- [[Weather-And-Race-Format]]
- [[Where-Your-Save-Lives]]
- [[DLC-And-Missing-Content]]
- [[Rivals-And-Grids]]
- [[Navigating-Without-A-Mouse]]
- [[Playing-In-VR]]
- [[Special-Events]]
- [[Updating-And-Uninstalling]]
- [[Reporting-A-Bug]]
- [[Glossary]]
- [[Troubleshooting]]

---

**English** · [Español](ES-Settings) · [Português](PT-Settings) · [Italiano](IT-Settings) · [Deutsch](DE-Settings) · [Français](FR-Settings) · [Русский](RU-Settings) · [한국어](KO-Settings)

_Zero to Apex 0.8.3 - page reviewed 2026-12-22._

_This wiki is regenerated from the app itself; edits made here are overwritten._
