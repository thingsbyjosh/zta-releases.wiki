# Where your save lives

Everything Zero to Apex writes about you sits in one folder on your PC, and each of your careers is a folder of its own inside it.

## The folder

`%LOCALAPPDATA%\ZeroToApex`. Paste that into the address bar of any Explorer window and it opens; spelled out, it is `C:\Users\<your name>\AppData\Local\ZeroToApex`. The shortcut from inside the app is **Settings** → **Support** → **View log**, which opens the `logs` subfolder of that same place. Step up one level and you are looking at the whole thing.

| Inside | What it holds |
|---|---|
| `saves\profiles\` | One folder per career. This is the part worth backing up. |
| `saves\active_profile.txt` | Which of those careers loads the next time you play. |
| `config.json` | The settings that belong to the app rather than to a career: language, where AMS2 is installed, the headset panel, **Most cars on track**. |
| `account.json` | Your Patreon link, so **Settings** → **Account** does not ask again on every launch. |
| `logs\` | `zta_support.log` and `zta_engine.log` — the two files to attach when you report a bug. They are rotated once they get big, so the folder does not grow without end. If the app itself dies on startup it leaves a third file, `app_panic.log`, here too. |
| `data\` | Car photos, track maps, calendars, series and the skin catalog. Also the special events downloaded from the internet, kept here so they still work with no connection. The app refreshes the calendars, series and recommended liveries here on its own the first time you open it after an update. |
| `cache\` | What the mod worked out about the content installed in your copy of AMS2, plus your per-pack choices from **Settings** → **Content & DLC**. |
| `telemetry_queue.json` | Races that could not be sent when they finished, waiting for your connection to come back. Set **Share race data** → **Send race data** to **Off** and what was waiting is deleted instead of sent. |

Only `saves\` is irreplaceable. Everything else the app rebuilds: delete `config.json` and the welcome wizard runs again, delete `data\` and **Settings** → **Game assets** → **Regenerate** puts the images back. Deleting `cache\` costs you only your pack choices, which go back to **Auto**.

## Three careers, three folders

The Play window, before it links to AMS2, shows **Driver profile** with three slots. A filled slot is a career, the one you are playing is marked **Active**, and **Play** stays disabled until one is picked — *Pick a career, or create one, to start*. An empty slot is a **New career** button with a large **+**; pressing it turns the slot into a **Career pace** choice, **Easy**, **Normal** or **Hard**, and picking one creates the career and names it **Save 1**, **Save 2** or **Save 3**. That pace is fixed for the life of that career. **Easy** and **Hard** stay visible as a small chip on the slot afterwards; **Normal** is the default and shows nothing.

The ✕ in a slot's corner asks **Delete this profile?**. Confirm with **Delete** and the career's folder goes with it: money, contracts, championships, race log, all of it. There is no undo and no recycling step.

**Settings** → **Profiles** does the same three things while the game is linked — **Switch**, **Delete**, which asks **Delete forever?**, and **Create**, which asks you to type a name instead of numbering it for you — and adds one the Play window does not: a career can be created in **Sandbox** mode, *everything unlocked from the start plus 10,000,000 CR. No calibration race.* Either way the ceiling is the same: **Max 3 profiles — delete one to add another.**

Switching career rewrites the AI grids, so **Settings** tells you to restart AMS2 afterwards. The grids on track are the ones the game read when it started.

## What belongs to a career, and what does not

A career folder holds your money and your cars with the liveries you bought them in, your contract with its objectives and years left, your inbox, live negotiations, seat disputes and rivalries, the standings of every season you have closed, and the race log behind **Times**. It also holds your Rating and your reputation points, which are two different numbers.

Worth knowing before you go looking for either of them in there: the top right corner of the app shows the label **REP** followed by a four-digit number, and **that number is your Rating, not your reputation points**. The label is in the wrong place and it will be corrected. Your reputation points are the smaller number in **Market**, under **REPUTATION**. [[Glossary]] sets out which is which.

Some settings live inside the career too, so they can differ between your three: the adaptive difficulty of each category, your **Weather source** choice and the **Safety car / Full Course Yellow** rule. The rest — language, the paths to AMS2, the headset panel, **Most cars on track**, your **Send race data** answer, your Patreon link — is app-wide and shared by all three careers.

The guided tooltips are a third case. They are remembered by the app itself rather than in this folder, and per installation rather than per career: starting a new career does not replay them, and copying your folder to another PC does not carry them across. **Settings** → **Interface tutorial** → **Show again** brings them all back. The same goes for a handful of app preferences you set outside the wizard, such as **Auto-switch focus**.

## When it gets written

There is no save button. The mod writes whenever something changes — a race settled, a contract signed, a card bought, a difficulty nudged — and it writes from inside AMS2, so your career is only being recorded while the game is linked. Before you connect, the app only creates the career's folder and notes which slot you picked.

Each write goes to a temporary file and then replaces the old one in a single step, so an interrupted write leaves the previous save whole instead of half of a new one. A `career.sav.tmp` left sitting in a career folder is the visible sign that the replacement did not go through; the **Activity log** says so in as many words.

## Backing one up, or moving it to another PC

Close AMS2, then copy the career's folder out of `saves\profiles\`. That folder is the whole career. To restore it, or to carry it to another machine, drop it back into `saves\profiles\` and it turns up as a slot in the Play window on the next start. The window only ever draws three slots, so a fourth folder is simply not shown: make room first.

Copy only the career folders when the destination is a different PC. The whole `ZeroToApex` folder carries `config.json`, and that file holds the path to AMS2 on the machine you copied it from; there is no path field in **Settings** to correct it afterwards. If you copied everything and the app never links to the game, delete `config.json` and run the welcome wizard again — your careers are not touched by that.

## Bringing in a career from an older build

The last step of the welcome wizard, **Your career**, offers **Import existing save** — *Bring a career.sav from a previous build.* It asks for the folder that contains `career.sav`, not for the file itself; pick a folder without one and it shows an error and stays on the step.

An imported save is copied into the `saves\` folder and shows up in the Play window as a career called **Default**. The first time you pick that slot it is filed into a career folder of its own inside `saves\profiles\`, like any other. Saves from older versions are brought up to date as they load, keeping their per-category difficulty, weather mode, yellow flags and contracts.

## What the mod writes outside its own folder

Your AMS2 installation, and your AMS2 user folder.

It writes its AI grids into `UserData\CustomAIDrivers` there, backing up any file of yours it has to move aside. **Settings** → **Game files** → **Restore originals** hands those back and removes the mod's own; close AMS2 first, and expect the mod to write its grids again the next time you play. Skin packs you drop onto the window go into the game's custom livery overrides, and never into the AI folder, even when the pack ships one of its own.

The mod also loads through a `dinput8.dll` placed in the game folder. It is taken back out when you close the app, Alt+F4 included, and the uninstaller removes it too — which is why the uninstaller insists on closing AMS2 first, since the game holds that file open while it runs.

The one file it touches outside the install is the game's display configuration, and only if you ask: the welcome wizard's **Fix it for me** switches AMS2 to borderless for you and keeps a copy of the original beside it.

## Updating, uninstalling, and the old folder name

Installing a new version does not touch `saves\`. Your careers survive updates and reinstalls.

The uninstaller deletes your careers only if you tick its option to delete application data. Leave it unticked and the folder stays behind for the next install. Tick it and both this folder and the older `AMS2Career` one are removed for good.

If you have been here since before the rename, `AMS2Career` in the same place is that older home. On the first start after updating, the app renames that whole folder to `ZeroToApex`, and it only does that while there is no `ZeroToApex` folder yet — it will not merge two of them or write over one. If the rename cannot happen, the mod carries on reading `AMS2Career` where it is, so your career keeps loading either way. Two folders side by side means the rename never ran: the mod is using `ZeroToApex`, and anything you still want out of `AMS2Career` you have to move yourself.

## If something looks wrong

- **"I opened the app and my career is gone"** - check which slot shows **Active** in the Play window; a different one may be selected. If no slot shows your career at all, look for its folder in `saves\profiles\`. A missing save is not an error to the mod: it simply starts a fresh career.
- **"The welcome wizard came back after an update"** - the app could not read `config.json`, so it asks again. Your careers are untouched in `saves\`. Finish the wizard and pick your slot.
- **"There is a career.sav.tmp in my career folder"** - the last save could not replace the previous file. The previous one is intact, and the usual culprit is an antivirus or a cloud sync holding the folder open. Exclude `%LOCALAPPDATA%\ZeroToApex` from both.
- **"I deleted the wrong slot"** - it is gone. Only a copy you made yourself brings it back.
- **"There are two folders and one has a mangled name"** - Windows user names with accents used to produce a second folder with the accent broken. The mod merges it back into the right one when it starts, and the merge never overwrites a file that already exists on the correct side.
- **"The corner says REP but that four-digit number is not my reputation"** - it is your Rating. The label is wrong and will be corrected. Your reputation points are in **Market**, under **REPUTATION**.
- **"A setting I changed shows up in my other career"** - language, paths, the headset panel, **Most cars on track** and your **Send race data** answer are shared by all three. Only difficulty, weather and the yellow flag setting belong to one career.
- **"There is still an AMS2Career folder next to ZeroToApex"** - the rename from the old name never ran, because the new folder already existed. Nothing was merged and nothing was lost. The mod is reading `ZeroToApex`; move anything you still want across by hand, with the app closed.
- **"The app is open but nothing is being saved"** - the career is only written while AMS2 is linked. Check the connection state on the Play screen: **Not connected to the game** means nothing is being recorded.

## See also

- [[Installing]]
- [[Updating-And-Uninstalling]]
- [[Settings]]
- [[Creating-Your-Driver]]
- [[Glossary]]
- [[Reporting-A-Bug]]
- [[Troubleshooting]]

---

**English** · [Español](ES-Where-Your-Save-Lives) · [Português](PT-Where-Your-Save-Lives) · [Italiano](IT-Where-Your-Save-Lives) · [Deutsch](DE-Where-Your-Save-Lives) · [Français](FR-Where-Your-Save-Lives) · [Русский](RU-Where-Your-Save-Lives) · [한국어](KO-Where-Your-Save-Lives)

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._

_This wiki is regenerated from the app itself; edits made here are overwritten._
