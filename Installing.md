# Installing

Zero to Apex installs like any other Windows program, and the first time you open it a five-step wizard finds your game, checks one game setting and prepares its images.

## Before you download

Zero to Apex 0.8.3 needs **Automobilista 2 V1.7.0** (builds 1.7.0.24 and 1.7.0.25). On the Steam `previousbuild` branch, keep 0.8.2. If you are updating, back up `%LocalAppData%\ZeroToApex\saves` first, do not open an updated career with 0.8.2 again, and after installing go to **Settings** → **Game assets** → **Regenerate**. See [[Versions-And-Updates]].

Launch Automobilista 2 once and let it reach the menus. Step 2 of the wizard looks for the game's user folder by the display configuration file the game writes on its first run, so on a machine where the game has never started there is nothing there to find.

Check your free space as well. Step 4 generates the car photos and track maps from your own copy of the game: it needs about 10 GB of temporary space while it works and keeps about 450 MB when it finishes. The temporary space has to be free on the drive Windows uses for temporary files, which is usually your Windows drive even when the game itself sits somewhere else.

## Getting the installer

Take the installer from the official GitHub release page and from nowhere else. Every release uploads a `SHA256SUMS.txt` next to the installer, so you can confirm the file before you run it. In PowerShell, `Get-FileHash <the installer> -Algorithm SHA256` prints the hash of what you have; if it matches the published one, you downloaded the published bytes. That is what a hash proves. It does not by itself prove that any file is safe.

Run it, then open **Zero to Apex** from the Start menu.

## Windows warnings and antivirus

The download is signed. A certification authority checked the identity behind it, so the install prompt names a publisher instead of saying unknown. What it names is the developer's legal name, not the brand — that kind of certificate is issued to a person, so "Zero to Apex" is not the name you will read there.

You can still meet the blue **Windows protected your PC** screen for the first few downloads of a new version. That screen counts how many people have already run that exact file, not what is inside it, and no certificate of any kind skips it. Click **More info**, then **Run anyway**.

Some scanners go further and act on the files themselves. Two things about the app invite that. Its files are brand new on every release and almost nobody has run them yet, which is enough on its own for an engine that scores by reputation. And to get inside the game it puts a file called `dinput8.dll` into your Automobilista 2 folder before launching, which is a mod folder writing into a game folder. Neither of those is a verdict on the contents. Verdicts also move on their own, without anybody touching the code, so a version that came back clean can be flagged a month later by one engine and by no other. If yours complains, send us the exact wording and the name of the engine that said it.

If something gets blocked or disappears, work through it in this order:

1. Open **Protection History** in Windows Security and read what was taken and what it was called.
2. Check the installer's SHA-256 against the list published with that release.
3. If it does not match, delete it and download again from the official release page.
4. If it does match and you believe the block is wrong, report it to your antivirus vendor as a false positive. That is what gets it fixed for everyone, not just for you.

Restore anything already in quarantine before you launch the app. A file that was quarantined and then partly put back is the usual cause of the damaged-extraction-tool error in step 4.

If after all that you decide to make an exception, three folders cover the files the app writes: the folder you installed it into, `%LOCALAPPDATA%\ZeroToApex`, where your career, your settings and your logs live, and your Automobilista 2 game folder, where that loader sits while you play alongside the AI grid files the mod writes and any skins you install through the app. Exclude those folders, not a whole drive, and never in place of checking the hash first.

## The five steps

The header counts them, **Step 1 of 5** through **Step 5 of 5**, with dots beside it. **Continue** at the bottom right is greyed out until the step you are on is satisfied, and **Back** takes you to the previous one.

**1. Language.** Pick one; the app starts in your system language. The whole app changes the moment you press it, wizard included. Later on you switch it with the flag button in the top bar.

**2. Finding Automobilista 2.** Two rows, **Game installation** and **Game user folder**. Each shows the path it found on the left and a status chip on the right; a green **Found** on both means you are done here. Detection only looks for Steam itself in its two standard locations under Program Files on your C: drive; the game can then live on any drive, because the app follows your Steam library list from there. A Steam client installed somewhere unusual is what makes the search come back empty. When a row says **Not found**, press **Choose folder…** and point at it yourself. The wizard checks what you picked and tells you if it is the wrong folder: **Couldn't find AMS2AVX.exe there.** for the installation, and **Couldn't find graphicsconfigdx11.xml there. Run the game once, then retry.** for the user folder, which is the message you get when the game has never been launched. **Continue** stays off until both rows are green.

**3. Display requirement.** The app explains itself here: **The app covers the game window in management mode, so AMS2 must run in borderless.** If you are already set, you get **Borderless is enabled.** and can move on. If not, you get **AMS2 is not in borderless mode.** and two buttons. **Fix it for me** changes the setting for you, keeping a copy of your original display configuration first. **Re-check** reads the setting again, which is what you press after changing it inside the game yourself. The game must be closed for the app to touch that file, and while it is open you get **Close AMS2 first so I can edit the display config.** and the fix button is disabled. **Continue** does not light up until the app reads borderless, and there is no way past this step without it.

**4. Prepare game assets.** Press **Generate now** and it runs, showing a progress bar and a line naming what it is unpacking and converting, with a **Cancel** button underneath. It takes roughly three to six minutes. The images are made from your own installation; nothing from the game is redistributed. You can skip the step entirely by pressing **Continue**, in which case the app runs on placeholder images and you generate the real ones later from **Settings**, under **Game assets**, with **Regenerate** — that tab only appears once the app is linked to the game. What you cannot do is advance while it is running.

**5. Your career.** Three cards, and the card is the button: there is no **Continue** on this step. Only **Import existing save** does any work here. It opens a folder picker so you can bring a career across from an older build: pick the folder that holds the `career.sav`, not the folder above it, and the app copies that file into its own folder under `%LOCALAPPDATA%\ZeroToApex`. If the folder you picked has no save in it, the wizard says so on the spot — though what it prints today is a short code, not a sentence. If the save is from a build the engine can no longer read, you find that out later, when it tries to load it. **New career** and **Just explore** both simply close the wizard and leave you on the same screen, which is where the career itself gets created.

Everything you chose is written to `%LOCALAPPDATA%\ZeroToApex`. The wizard does not run again unless that configuration goes missing, comes back unreadable, or no longer holds a path to your game.

## When step 4 fails

Failures show up in red under the step, and the app replaces the raw technical dump with something you can act on. There are three it recognises by name.

| What it says | What to do |
|---|---|
| **The extraction tool needs the .NET Runtime for 64-bit Windows, and it is not installed on this PC.** | Install the .NET Runtime, making sure you take the x64 build. The message links the download page. |
| **Not enough temporary disk space (~10 GB needed during generation).** | Free space on the drive Windows uses for temporary files, which is not necessarily the drive you installed on. |
| A message that the extraction tool shipped with the app is damaged and cannot start | An interrupted install, or an antivirus that quarantined part of it. The message ends with what to do: **Reinstall the app — and if your antivirus flags it, allow the install folder — then try again.** |

Anything else appears as **Generation failed:** followed by the underlying reason. Copy that red line before you leave the step: the wizard shows it, it does not file it anywhere. The same run started later from **Settings** reports it as **Failed:** instead, and that one is recorded in the **Activity log** — **Settings**, **Support**, **View log** opens the folder holding the files to attach to a bug report.

**Retry** re-runs the whole step. It is safe to run more than once: images that already exist are kept and only the missing ones are made. The temporary files are cleaned up on every exit, including when you cancel.

## What you see next

Finishing the wizard does not drop you into a career. It leaves you on the launch screen, which says **Not connected to the game** and shows no tabs, because nothing in the career works until the app and Automobilista 2 are joined up.

Your careers live here, under **Driver profile**, in three slots. An empty slot reads **+ NEW CAREER**; press it and the slot turns into **Career pace**, and picking **Easy**, **Normal** or **Hard** creates the career. It can be changed later in **Settings**: it scales the money, REP and XP you earn, and it does not touch the AI on track. Until a slot is selected, **Play** is greyed out and the line under it reads **Pick a career, or create one, to start**.

**Play** is the only way in. It puts the mod's file into your game folder and then starts AMS2 through Steam. A game you started yourself from Steam is plain Automobilista 2, and the app will offer to restart it.

Once you are linked and the app shows its tabs, look at the top right corner. It shows your name and, under it, **RATING** with a four-digit number. Reputation points are a separate number, shown as **REP** on **Results**.

## If something looks wrong

- **"The wizard came back after I had already set everything up"** - the app only skips it when its configuration file reads back cleanly, so a missing or corrupted `%LOCALAPPDATA%\ZeroToApex` sends you round again. Your save is a separate file and is not lost by this.
- **"Step 2 cannot find my game and I definitely own it"** - detection only searches Steam's two standard install locations. Use **Choose folder…** and point at the folder that holds the game.
- **"The user folder row stays red"** - that row is looking for a file the game writes on its first launch. Start Automobilista 2, reach the menus, close it, then press **Choose folder…** again.
- **"Fix it for me does nothing"** - the button is disabled while the game is running, with **Close AMS2 first so I can edit the display config.** underneath it. Close the game and press **Re-check**.
- **"The import step showed me a short code instead of a sentence"** - it means the folder you picked has no `career.sav` in it. Pick the folder that contains the file, not the folder above it.
- **"Asset generation stopped near the beginning"** - read the red line rather than retrying blind. Missing runtime, no temporary space and a damaged extraction tool each say so, and each needs a different fix.
- **"Everything installed, but every car looks the same"** - you skipped or cancelled step 4, so you are on placeholders. **Settings**, **Game assets**, **Regenerate**.
- **"My antivirus deleted something during the install"** - restore it from quarantine first, then verify the installer's SHA-256 against the release list before installing again.
- **"My scanner calls it a virus. Is it safe?"** - check the hash against `SHA256SUMS.txt` first: that tells you nobody swapped the file on the way to you. Then report the detection to your vendor as a false positive, and send us the wording and the engine's name. Only after that is an exception worth making, and only for the three folders listed above.

## See also

- [[Requirements-And-Compatibility]]
- [[Linking-With-AMS2]]
- [[Required-AMS2-Settings]]
- [[Creating-Your-Driver]]
- [[Where-Your-Save-Lives]]
- [[Updating-And-Uninstalling]]
- [[Settings]]
- [[Troubleshooting]]
- [[Reporting-A-Bug]]
- [[Glossary]]

---

**English** · [Español](ES-Installing) · [Português](PT-Installing) · [Italiano](IT-Installing) · [Deutsch](DE-Installing) · [Français](FR-Installing) · [Русский](RU-Installing) · [한국어](KO-Installing)

_Zero to Apex 0.8.3 - page reviewed 2026-12-22._

_This wiki is regenerated from the app itself; edits made here are overwritten._
