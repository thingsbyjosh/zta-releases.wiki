# Updating and uninstalling

How the app updates itself, what it writes into your Automobilista 2 folder, and how to get every one of those files back.

## Updating to 0.8.3

Back up `%LocalAppData%\ZeroToApex\saves` first. This version works with AMS2 V1.7.0 only; if you stay on the `previousbuild` branch on Steam, keep 0.8.2. After installing, go to **Settings** → **Game assets** → **Regenerate**, and do not open an updated career with 0.8.2 again. [[Versions-And-Updates]] has the steps.

## Updating the app

The app checks for a new version each time it opens. If there is one, a panel headed **Update available** appears with the version number, a **What's new** list and two buttons.

**What's new** is one headline per change, with the number of changes counted beside it. **Show the detail** opens the paragraph under each headline and **Headlines only** folds them away again. When a release's notes are not written in that shape the block is simply not drawn, and the rest of the panel works as usual.

**Later** puts the panel away until the next time you open the app. It never appears over a race you have already launched.

You can also go looking for it. **Settings** → **Updates** shows **Current version** and a **Check for updates** button, and answers with **You are up to date** or with the version that is available, followed by the same **What's new** block and an **Install now** button. The screen with the **Play** button prints the installed version in the bottom left corner, with that same status line beside it.

**Install now** downloads the release, showing **Downloading…** with a percentage, then says **Restarting to apply the update…** and restarts the app for you. If anything fails the line reads **Update error** with the reason and nothing is installed. The startup panel then leaves you only **Later**; **Settings** → **Updates** turns its button back into **Check for updates**, which is where you try again. The app takes updates from official releases only, which is what the line under that heading says.

Close Automobilista 2 before you install one. The update does not close the game for you and does not touch your AI files, but the app restarts to finish, and a game that is already running keeps the build it started with. The app puts it in its own words when you try to attach to a game that is already open: *Windows only reads the overlay file when the game starts, so it has to be restarted.*

## What an update does to your career

Careers, profiles, settings and logs live in `%LOCALAPPDATA%\ZeroToApex`, and installing a version does not touch that folder. A career opened in a newer version is updated, and going back to an older one is not supported. A save written by an older build opens after updating with its per-category difficulty, weather mode, yellow-flag setting, telemetry choice and contracts as they were. If your career came from a build that kept its files under the old folder name, the app still finds it. A career left loose outside the saves folder is filed into it on the next start, season and championship standings included, and it never overwrites a newer one sitting there.

What an update does change is the mod's own data: calendars, series and the recommended livery list. The app checks that data every time it starts and copies the new version in when it has changed, so it lands on the first start after installing — which is the restart the updater does for you.

## After an Automobilista 2 update

Two things are worth doing when the game itself updates.

New cars and tracks need their pictures. **Settings** → **Game assets** → **Regenerate**, which tells you what it will do: *Regenerate after an AMS2 update to pick up new cars and tracks. Existing images are kept; only missing ones are created.*

If the mod has not caught up with the game yet you get the screen **AMS2 version not supported**, which names the version you have and the versions this build supports, and offers **Check for a mod update** and **Continue anyway (at your own risk)**. Take the first one before the second.

## What the mod writes into your game folder

Three things, and they come back three different ways.

| What | Where | Who takes it back |
|---|---|---|
| AI grids for the classes you race | `UserData\CustomAIDrivers` | the app when you close it, **Restore originals**, and the uninstaller |
| `dinput8.dll`, the file the game loads the mod through | next to the game's executable | the app when you close it, and the uninstaller |
| Livery packs you installed from **Skins** | `Vehicles\Textures\CustomLiveries\Overrides` | nobody |

Before writing a grid, the mod sets your own file for that class aside and keeps it. A file it never wrote over is not its to touch, and stays where it is.

`dinput8.dll` is removed when you close the app, Alt+F4 included, and cleaned up on the next start if the app was killed rather than closed. Windows will not delete a file the game has open, so if Automobilista 2 is still running the app waits for it to quit before removing it; if the game outlasts that wait, the next app start does the job. If you already had a `dinput8.dll` of your own there, it is moved aside under the same name with `.ztobak` on the end, and put back when the mod's copy goes.

## Getting your original AI files back

The button is on the screen with **Play**, in the bottom left corner, on the same line as the version: **Restore originals**. It turns into **Confirm restore** and **Cancel**, two clicks, because it overwrites files. Hovering the button shows the whole rule: *The career mod writes its own AI grids to UserData\CustomAIDrivers, backing up any file you already had. This restores your originals and removes the mod's files. Close AMS2 first; the mod will rewrite its grids next time you play.*

Automobilista 2 has to be closed. With the game running you get **Close Automobilista 2 first — its files are in use while the game runs.** and nothing is touched. If the app cannot work out whether the game is running, it refuses in the same way and shows the error it hit instead: closed is the only state it will act in. The button is also greyed out while the app is launching the game or still connecting, so let that screen settle first.

When it works it answers **Done — {n} of your files restored, {n} mod files removed.** Those are two different counts. Restored means your own files put back. Removed means the mod's grids in classes where you never had a file of your own. If the first number is smaller than you expected, that is the design: it only gives back what it took.

The restore holds until the next launch. Pressing **Play** writes the mod's grids again before the game starts, so the named rivals come back and your files go aside again. If you want that folder left alone for good, uninstall, or stop launching the game from the app.

If you would rather look for yourself, the backups are in that same folder, beside the files they came from: your original keeps its own name with `.careerbak` on the end. Searching the folder for that word finds every file the mod set aside. Putting one back by hand is a matter of closing the game, deleting the mod's version and taking the suffix off — the button does exactly that for all of them at once.

The button touches that one folder and nothing else. `dinput8.dll` is not part of it, and goes when you close the app.

Both counts go into the log, at **Settings** → **Support** → **View log**, so you can check afterwards that it ran.

**No configuration found — complete the first-run wizard first.** means the app does not know where Automobilista 2 is installed. Finish the welcome wizard, which is what the app opens with when it has no configuration, and try again.

## Uninstalling

Uninstall **Zero to Apex** from Windows the way you uninstall anything else.

Its confirmation page carries one checkbox of its own, **Delete the application data**, and it starts unticked.

- Unticked, `%LOCALAPPDATA%\ZeroToApex` stays where it is with your careers, profiles, settings and logs. Install the app again later and it picks them straight back up.
- Ticked, that folder is deleted, careers included. The app keeps no copy anywhere else. If there is any doubt, copy the folder somewhere else first.

Then it cleans the game folder, and it talks to you while it does:

1. If Automobilista 2 is open: *Automobilista 2 is running and must be closed to restore your AI files and remove dinput8.dll from the game folder. Anything you have on track will be lost. Click OK to close it, or Cancel to stop the uninstall.* Cancel stops the uninstall with nothing changed.
2. If closing it did not take: *Could not confirm Automobilista 2 was closed. If it is still running, the next step may offer a retry.*
3. It restores the AI files exactly as the button does, and takes `dinput8.dll` back out of the game folder.
4. If that file is still locked: *dinput8.dll may still be in use, or the restore step failed to run. Close Automobilista 2 and retry, or cancel and remove it by hand later.* Retry once the game has really gone.
5. If anything else went wrong: *Cleanup finished with warnings (code N). If Automobilista 2 misbehaves, check for a leftover dinput8.dll in the game folder.* The uninstall still finishes. The number is worth quoting in a bug report.

Your data is deleted last, after that cleanup. Cancel at either of the first two prompts and the uninstall stops there, with nothing changed and your careers untouched. Cancel at the locked-file prompt and the uninstall carries on to the end instead: the file stays in the game folder for you to delete by hand, and a ticked **Delete the application data** still takes your data.

## What uninstalling leaves behind

Your liveries. The **Skins** tab installs packs into Automobilista 2 itself, one folder per car under `Vehicles\Textures\CustomLiveries\Overrides`, and that is game content rather than mod content: the game reads those liveries whether this mod is installed or not, packs you got elsewhere live in the same place, and clearing the folder out would take other people's work with it. So the uninstaller never opens it. To get rid of a livery, close the game, delete the car folder you no longer want, and start AMS2 again.

Your display setting. If you let the welcome wizard put the game into borderless with **Fix it for me**, that edit went into the game's own display config, and uninstalling does not undo it. A copy of the file as it was before the edit is sitting next to it. Set the window mode you want in the game's video settings.

Your own AI files, which is the point of the restore step. After an uninstall that folder holds what you put there and nothing else.

## Starting over from scratch

Sometimes the answer to a fault that survives everything else is to put the mod back the way it was
on day one. The order matters, and there is one trap in it.

1. **Copy your careers out first.** `%LOCALAPPDATA%\ZeroToApex\saves\profiles` is the folder that
   holds them. Copy it somewhere else — the desktop is fine. Nothing later in this list asks before
   deleting.
2. **Uninstall from Windows**, not by deleting folders. The uninstaller is what restores your own AI
   files and takes `dinput8.dll` back out of the game folder, and deleting by hand skips both.
   Answer its prompts; the section above walks through each one.
3. **Then delete the two leftover folders.** This is the trap: there are two, in the same place, and
   their names differ only by the spaces.

   | Folder | What it holds |
   |---|---|
   | `%LOCALAPPDATA%\Zero to Apex` | The application itself, where the installer put it |
   | `%LOCALAPPDATA%\ZeroToApex` | Your careers, settings, logs and downloaded data |

   Delete a folder that has been there since before the rebrand as well, if you find one:
   `%LOCALAPPDATA%\AMS2Career`. Careers were moved out of it automatically, so by now it holds
   nothing you need.
4. **Install again**, and point the welcome wizard at your game as you did the first time.
5. **Bring your careers back** with **Import existing save** in the wizard, or by putting the folder
   you copied in step 1 back where it was.

Two things a clean reinstall does not touch, because neither belongs to the mod: the liveries you
installed into Automobilista 2, and the borderless display setting if you let the wizard change it.
Both are covered under what uninstalling leaves behind, above.

## If something looks wrong

- **"I uninstalled and the mod's skins are still in the game"** - they are liveries you installed into Automobilista 2, not mod files, and the uninstaller leaves the game's livery folder alone on purpose. Close the game and delete the car folders you no longer want under `Vehicles\Textures\CustomLiveries\Overrides`.
- **"Restore originals tells me to close AMS2 and the game is closed"** - a process left behind still counts. Look for AMS2AVX.exe in Task Manager and try again. If the message is an unfamiliar error rather than that line, the check itself failed and nothing was touched, which is deliberate.
- **"I restored my files and the mod's drivers are back on the grid"** - **Play** rewrites the grids before every launch. The restore lasts until then.
- **"The restore put back fewer files than there are in the folder"** - it only returns files it set aside. The rest were never written over.
- **"I uninstalled and the game still behaves as if the mod were there"** - a `dinput8.dll` left in the game folder, which is exactly what the cleanup warning points at. Delete it with the game closed. If you had one of your own, its copy is beside it with `.ztobak` on the end; take that off to put it back.
- **"I updated and a calendar or a series still looks like the old one"** - the new data lands on the first app start after the update. Close the app completely, open it again, then restart AMS2 so it re-reads the grids.
- **"The update panel keeps coming back"** - **Later** only hides it for that session, not for good.
- **"I ticked Delete the application data and I want my career back"** - nothing kept a copy. If you have a `career.sav` from before, the welcome wizard's **Import existing save** brings it in.

## See also

- [[Installing]]
- [[Where-Your-Save-Lives]]
- [[Requirements-And-Compatibility]]
- [[Skins-And-Liveries]]
- [[Rivals-And-Grids]]
- [[Versions-And-Updates]]
- [[Troubleshooting]]

---

**English** · [Español](ES-Updating-And-Uninstalling) · [Português](PT-Updating-And-Uninstalling) · [Italiano](IT-Updating-And-Uninstalling) · [Deutsch](DE-Updating-And-Uninstalling) · [Français](FR-Updating-And-Uninstalling) · [Русский](RU-Updating-And-Uninstalling) · [한국어](KO-Updating-And-Uninstalling)

_Zero to Apex 0.8.3 - page reviewed 2026-12-22._

_This wiki is regenerated from the app itself; edits made here are overwritten._
