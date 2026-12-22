# Requirements and compatibility

What Zero to Apex needs on your PC, which versions of Automobilista 2 it is validated against, and what it does when your setup is not one it knows.

## What you need

| | |
|---|---|
| Windows 10 or 11, 64-bit | The app is a Windows program. There is no Linux or macOS build. |
| Automobilista 2 bought and installed through Steam | The **Play** button starts the game through Steam, so Steam has to be installed and able to launch AMS2. |
| The game launched at least once | AMS2 only creates its user folder the first time it runs, and the app reads your display settings from there. |
| About 10 GB free on the drive Windows uses for temporary files, and about 450 MB kept afterwards | First run generates car photos and track maps from your own installation. The 10 GB is temporary and is freed automatically when the step finishes. |
| The .NET Runtime for 64-bit Windows | Only for that image step. Without it you get a message naming the download page, and you can skip the step and play with placeholder images. |

On Steam your game has to be on AMS2 1.7.0 (see below). Two settings inside AMS2 also have to be right: **Shared Memory** on **Project CARS 2**, and borderless. [[Required-AMS2-Settings]] covers both; the first-run wizard checks the borderless one for you.

Everything the mod does is single-player. It writes your race into the game's own **Custom Race** and reads the result back; it has nothing to do with online lobbies.

You do not need an account. **Connect Patreon** in **Settings** is only for supporter features. You do not need every DLC either: series whose content you do not own show **Requires DLC** and stay locked, and the rest of the career carries on without them.

## Finding your game

Step 2 of the first-run wizard, **Finding Automobilista 2**, shows two rows: **Game installation** and **Game user folder**. Each ends in a green **Found** or a red **Not found**, with **Choose folder…** beside it. **Continue** stays greyed out until both are green.

The search only knows the two standard Steam folders on C:. Where the *game* sits does not matter: a Steam library on a second disk is found normally, because the app reads your library list and follows it. What is not found automatically is a Steam client you moved somewhere else — then **Game installation** comes up **Not found** and you point at that folder yourself. The two rows are independent: the user folder is looked for in your Documents, so it can be green while the installation is red.

When a row comes up **Not found** on the automatic pass, the line under it says what it was looking for: **Couldn't find AMS2AVX.exe there.** for the installation, and **Couldn't find graphicsconfigdx11.xml there. Run the game once, then retry.** for the user folder. That second one is almost always a game that has been installed but never opened. If you then choose a folder by hand and it is the wrong one, the row shows the path you picked and stays red.

## Your screen

AMS2 has to run in borderless. The wizard says why on the **Display requirement** step: **The app covers the game window in management mode, so AMS2 must run in borderless.** It reads your setting and shows either **Borderless is enabled.** or **AMS2 is not in borderless mode.**, and **Continue** does not light up until it reads the first one.

**Fix it for me** makes the change for you and keeps a copy of the original display config beside it. It needs the game closed: with AMS2 open you get **Close AMS2 first so I can edit the display config.** and the button is disabled. If you would rather change it inside AMS2, do it there and press **Re-check**.

This step is what usually stops a triple-screen rig, because those setups are commonly left in a full-screen mode and the step will not go green until it reads borderless.

Resolution and aspect ratio are otherwise free. Triple screens, ultrawides and unusual aspect ratios are handled: when the mod walks the game's menus to set up your race it measures the band the game actually draws its menu in, instead of assuming the menu fills the screen, so a wide desktop where AMS2 centres the menu with black sides works the same as a single 16:9 monitor.

The app itself is an ordinary window on one of your screens. It remembers where you put it — position, size, monitor and whether it was maximised — and opens there next time; if that monitor is no longer connected it opens on one that is. In management mode it goes full screen on the screen it is on, and the ❐ button at the top right puts it back to a window. That choice sticks: the app returns to whichever of the two you last chose.

## Which versions of AMS2 work

Each release of the mod is validated against specific builds of the game. Zero to Apex 0.8.3 needs **Automobilista 2 V1.7.0**: builds 1.7.0.24 and 1.7.0.25. If you stay on the `previousbuild` branch on Steam, keep Zero to Apex 0.8.2. The list that matters is the one printed in the app.

When you press **Play** on a build that is not on that list, the app stops before starting anything and shows an amber panel, **AMS2 version not supported**, naming the version it read from your game and the ones this build supports. You get two ways out. **Check for a mod update** looks for a newer Zero to Apex, and turns into **Install now** when there is one. **Continue anyway (at your own risk)** plays regardless, and the panel says what you are accepting: running on an unvalidated build can crash the game.

If the version cannot be read at all, you are not blocked and the game launches normally.

A second, quieter case: the game starts and links, but the mod cannot attach to that build. **Hub** then shows **Safe mode: this AMS2 build is not supported; game actions are disabled.** in amber. You can look around your career, but nothing that touches the game will work until the mod catches up.

## Graphics drivers and overlays

If another program inserts its own layer between AMS2 and your screen, the mod's in-game panel can end up with nowhere to draw: races get set up correctly but you see nothing happening in the game.

The mod detects that wrapping when the game starts and writes a line into the support log naming the program responsible. When it recognises NVIDIA Smooth Motion the line carries the fix: NVIDIA App > Graphics > Automobilista 2 > Smooth Motion off, then restart the game. For anything else it tells you to close your capture and overlay tools, or turn off their DirectX hook for AMS2, and restart the game. Read the log from **Settings**, **Support**, **View log**.

## Memory

Some machines freeze for a long stretch when you press **Race**, with the game's memory use climbing while nothing happens. The switch for that is at the bottom left of the **Play** screen: **Low RAM (experimental)**. Its own tooltip states the trade: it stops the mod doing a heavy full-memory search while the race loads. It applies the next time you launch the game.

## Living with other mods

To get inside the game the mod puts a file called `dinput8.dll` in your AMS2 folder before launching, and the game loads it on startup. Three consequences worth knowing.

The file is removed when you close the app — if AMS2 is still open, the app waits a short while for the game to close, because Windows will not delete a file the game has loaded — and if it could not be removed then, it is cleaned up the next time the app starts. So AMS2 launched straight from Steam, with Zero to Apex closed, is your plain unmodded game.

If another program had put its own `dinput8.dll` in your AMS2 folder (wheel and force feedback tools do), it is moved aside, never overwritten, and goes back when ours is removed. While ours is in place the mod passes everything through that program's file, so it keeps working.

Windows only reads that file when the game starts. That is why, if you launch AMS2 yourself and then open the app, you get **AMS2 is running but not linked to the app.** and the main button becomes **Restart AMS2**. Pressing it does not close anything yet: it explains itself with **AMS2 is already open. Windows only reads the overlay file when the game starts, so it has to be restarted. Any race in progress will be lost.** and waits for a second press on **Yes, close and restart**.

The rest of your installation is left alone. The mod writes its AI grids into the game's own AI drivers folder, backing up any file you already had. **Restore originals** hands them back and deletes what the mod wrote. It sits at the bottom left of the **Play** screen, beside the version number, and it takes two presses: the second one reads **Confirm restore**. It only works with the game closed — otherwise you get **Close Automobilista 2 first — its files are in use while the game runs.** The mod writes its grids again the next time you press **Play**.

Optional real liveries are installed into the game's `Overrides` folder, the same place a manual skin install uses.

## Antivirus

Security software sometimes takes an interest in the file above, or in the app itself. If it is quarantined, **Play** fails with the panel **AMS2 bridge could not start** and a line naming what is missing, followed by three steps: check Windows Security's protection history for a quarantined Zero to Apex, reinstall only from the official release and verify its published SHA-256, and submit the file to your security provider as a false positive if it was blocked. The image-generation step can be hit the same way, and says so: **The extraction tool that ships with the app (PCarsTools.exe) is damaged, so it cannot start.**

## Linux, Proton and the Steam Deck

Not supported. The only thing published is a Windows installer, and the only tested setup is Windows 10 or 11 on 64-bit. A Steam Deck runs the same Linux stack and gets the same answer.

Proton runs Windows programs, so the question keeps coming back. The catch is that Zero to Apex does not run beside your game. It reads your Steam library, puts a file into the game's folder, launches the game through Steam, attaches to it while it runs, and reads and writes the game's own user folder throughout. Every one of those crosses the boundary between the app and the game, and inside a compatibility layer the two are separate worlds unless somebody makes them share one. Nothing in the app tries to arrange that, and no part of it is tested there. If you get some of it working, we cannot help you with the parts that do not.

## VR

VR is supported and has its own pages. In short: the row on the **Play** screen switches between **Flat** and **VR**, and under **VR** the runtime choice is **SteamVR**, **Oculus VR** or **Choose in Steam** for anything that needs Steam's own launch picker. The floating panel inside the headset works on SteamVR and on Oculus. OpenComposite (with VDXR, PimaxXR, WMR or Meta's OpenXR) is detected by itself, and the panel shows in the headset there too.

## If something looks wrong

- **"It says Not found and my game is right there on my D: drive"** - the drive is not the problem. The app finds any Steam library; what it only looks for in the standard place is the Steam client itself. Use **Choose folder…** on the **Game installation** row and point it at the folder holding AMS2AVX.exe or AMS2.exe.
- **"Continue is greyed out and I cannot get past the wizard"** - one of the two rows on the detection step is not green, or the display step has not read borderless yet. Both gates are on the step you are looking at.
- **"With three screens it won't start"** - triple screens are supported. Check the **Display requirement** step first: those rigs are often left in a full-screen mode, and the wizard will not continue until it reads **Borderless is enabled.** Then check whether the app window opened on a screen you are not looking at; it reopens where you last left it.
- **"AMS2 didn't start in time."** - the app waits two minutes for the game to appear. Steam updating itself, a shader rebuild or a slow disk can beat that. Press **Play** again once the game is up.
- **"The amber panel says my AMS2 version is not supported"** - your game is not on 1.7.0, or it patched ahead of the mod. Check the version it names, then **Check for a mod update**. **Continue anyway (at your own risk)** is there if you accept the crash risk.
- **"Hub says Safe mode and nothing to do with the game works"** - the mod is linked but cannot attach to that build of AMS2. Same cause, same fix: update the mod.
- **"Generation failed and it talks about .NET"** - the tool that reads the game's files needs the 64-bit .NET Runtime. Install it and press **Retry**, or press **Continue** and generate the images later from **Settings**.
- **"Not enough temporary disk space (~10 GB needed during generation)."** - the space is needed on the drive Windows keeps temporary files on, usually the one Windows itself is installed on, not the one holding the game.
- **"AMS2 runs but I never see the mod's screen in game"** - something is probably wrapping the renderer. Read the support log first: it names the program. NVIDIA Smooth Motion and NVIDIA App overrides for Automobilista 2 are the common one; capture and overlay tools are the other. Turn the culprit off and restart the game.
- **"I launched AMS2 from Steam and the app will not link to it"** - the game reads the mod's file only at startup, so it has to be restarted. The button offers exactly that.

## See also

- [[Installing]]
- [[Linking-With-AMS2]]
- [[Required-AMS2-Settings]]
- [[Updating-And-Uninstalling]]
- [[Playing-In-VR]]
- [[DLC-And-Missing-Content]]
- [[Where-Your-Save-Lives]]
- [[Versions-And-Updates]]
- [[Troubleshooting]]
- [[Known-Limitations]]

---

**English** · [Español](ES-Requirements-And-Compatibility) · [Português](PT-Requirements-And-Compatibility) · [Italiano](IT-Requirements-And-Compatibility) · [Deutsch](DE-Requirements-And-Compatibility) · [Français](FR-Requirements-And-Compatibility) · [Русский](RU-Requirements-And-Compatibility) · [한국어](KO-Requirements-And-Compatibility)

_Zero to Apex 0.8.3 - page reviewed 2026-12-22._

_This wiki is regenerated from the app itself; edits made here are overwritten._
