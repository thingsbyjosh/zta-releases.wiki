# Reporting a bug

A report that gets fixed has four parts: what you expected, what happened instead, roughly when it happened, and the two log files the mod keeps for exactly this.

## The four parts

Three of them only you can write. Nothing in the log says them.

1. **What you expected.** "I expected the offer to be signable."
2. **What happened instead.** "The button did nothing."
3. **When, and how often.** The clock time gets your line found in seconds. Whether it happens every time or happened once decides how it gets chased.
4. **The logs.** Attached as files, not as screenshots of files.

Then the context that narrows it down: which career, your version from **Settings** → **Updates** → **Current version:**, and whether AMS2 was open or you were in the app on its own. If it is about a race, name the series, round, class and track. If it is about a seat, name the team.

The most useful thing you can do before sending anything is to reproduce the fault once, cleanly: restart the app, do the shortest sequence that triggers it, stop, copy the logs. A file covering one attempt is worth more than a file covering a whole evening.

## The two files

**Settings** → **Support** holds one card, **Activity log**: *A single file with everything that happened: races, purchases, difficulty changes, app actions. If something goes wrong, share this file with your report.* The **View log** button beside it opens `%LOCALAPPDATA%\ZeroToApex\logs` in Explorer.

Two files sit in there, and you want both.

| File | What it is |
|---|---|
| `zta_support.log` | Your session written out in sentences: what you opened, what the mod did, what failed and why. Read this one yourself before you write anything. |
| `zta_engine.log` | The detail from inside AMS2. Much longer and much more technical. Attach it anyway, because a crash is explained here and nowhere else. |

Both are plain text, and both stamp every line with the date and the time down to the millisecond. That is how a line in one gets matched to a line in the other, and to the moment you remember.

Neither grows forever. When one gets very large the mod starts it fresh on the next launch and writes a line saying it did, so copy them out soon after the problem rather than three sessions later.

## What is already in there, so you do not have to type it

- The app version and the interface language, on the first line of the session.
- Every folder the app went looking for at startup, each marked found or missing.
- Every screen you opened, in order, and for offers, negotiations and events the id of the one you were looking at.
- Every action the app sent to the game and what came back, refusals included, with the reason written out. An order that never reached the game at all is recorded as exactly that.
- Each race: your finishing position, the size of the field, the series, class and track, and your best lap.
- Whether every value of the race setup landed in the game, or which ones did not.
- Every movement of money, with what caused it.
- Difficulty changes, one line per category, including what the calibration race measured and any race the mod decided not to count.
- Car photos, track maps and pack images that failed to load, with the exact path that failed.
- Saves that could not be written, and whether your previous save survived.
- Interface crashes. The **Something went wrong** screen writes the failure to the log *before* it appears, so it is already recorded by the time you press **Restart the app**.

There is a ceiling on that last one. After a run of interface errors in a single session the log stops recording them and writes a line saying it has stopped, and identical errors in a row are collapsed into one. Both exist so a broken screen cannot bury everything else, and both are a reason to restart and reproduce the fault once instead of playing on for an hour.

## Read the log first, because some failures name their own fix

It is written to be read by you, not only by us.

When AMS2 throws our grid away and you end up racing generic drivers, the log says so, lists the drivers it did not recognise, and gives the fix: remove or disable the livery pack, or regenerate the grids from **Settings** and restart AMS2. When a track runs an aero-kit variant of a class the mod does not cover yet, the log says the livery pack is *not* to blame and asks you to report the class name, which it prints. When another program is wrapping the game's renderer and the in-game overlay cannot draw, it names that program and the setting to turn off. When the race setup could not be applied in time, it says which parts stayed as the game had them. When shared memory goes quiet during a race, it tells you the race cannot be scored and points you at **Options** → **System** → **Shared Memory** = **"Project CARS 2"** in AMS2.

Where a line carries a fix, you may not need to report at all. Where it does not, pasting the line beats describing it.

## After AMS2 closes itself

Start the app and link again. The support log opens the new session with a line saying the previous game session ended in a crash, and names the component that brought the game down. That single line is usually the whole report.

A file named `zta_crash_<date>_<time>.dmp` may also appear beside the logs. It is a snapshot of the game at the moment it died, and only the three most recent are kept so they cannot fill your disk. It is a large file, so send it only if you are asked for it. The log line is what gets read first.

## Things that are known already

Reporting these again costs you time and tells us nothing new.

**The REP number in the top right corner.** Under your name the app shows the label **REP** followed by a four-digit number. That number is your Rating, not your reputation points. They are two different things: Rating is your sporting level and is always four digits, while reputation points start at zero and stay small for a long time. The label is in the wrong place and it will be corrected. Until then, read that corner as your Rating, and read your reputation points on **Market**, under **REPUTATION**. [[Glossary]] sets out which number is which and where each one is shown.

**Safe mode: this AMS2 build is not supported; game actions are disabled.** and the **AMS2 version not supported** notice are the mod refusing to run against an AMS2 version it has not been checked against. That is a guard, not a failure. What is worth telling us is which AMS2 version you are on.

**Requires DLC** on a series, and a round locked to a circuit you do not own, are content you do not own rather than a fault. The log names the pack.

[[Known-Limitations]] carries the rest of the list.

## Where to send it

**Join the Discord** is the button at the bottom of the right-hand column on **Hub**, and on the Play window before the game is linked. It opens in your normal browser.

Sharing race data is a different thing. **Settings** → **Send race data** sends the class, track, launch settings, result and lap times of each race so the AI difficulty can be tuned, and it never carries a log or a message. Turning it on does not report anything, and turning it off does not stop you reporting.

## If something looks wrong

- **"View log opened an empty folder"** - the app creates the folder whether or not anything has been written into it. If `zta_support.log` is there and `zta_engine.log` is not, the mod never loaded inside AMS2. That is the thing to report, and the first file explains it.
- **"The app will not open at all, so there is no log"** - the folder still holds the last session that did run. Its final lines are the best evidence there is. Send them, and say that this is the run before the one that failed.
- **"The log stops halfway through my session"** - it stops recording interface errors after a run of them, and writes a line saying so. Restart, reproduce once, send that shorter file.
- **"The whole evening is in the file and I do not know what matters"** - go by time. Every line carries one, down to the millisecond.
- **"The file is too big to attach"** - zip it, or cut it down to the minutes around the fault and say that you cut it.
- **"I do not want my folder paths published"** - the startup lines list the paths the app checked, and those contain your Windows user name. Your driver's name is in there too. Edit them out before posting. Nothing else about your PC is recorded.
- **"I cannot find my version number"** - **Settings** → **Updates**, the line reading **Current version:**.
- **"I got Something went wrong and restarted before copying anything"** - the failure was written before the screen appeared, and restarting does not wipe the file. It is still there.
- **"My race was not scored and I want to report it"** - look for the shared memory line first. If it is there, the fix is in AMS2's own options, and that race is lost either way.

## See also

- [[Troubleshooting]]
- [[Known-Limitations]]
- [[Where-Your-Save-Lives]]
- [[Settings]]
- [[Glossary]]
- [[Versions-And-Updates]]
- [[VR-Troubleshooting]]

---

**English** · [Español](ES-Reporting-A-Bug) · [Português](PT-Reporting-A-Bug) · [Italiano](IT-Reporting-A-Bug) · [Deutsch](DE-Reporting-A-Bug) · [Français](FR-Reporting-A-Bug) · [Русский](RU-Reporting-A-Bug) · [한국어](KO-Reporting-A-Bug)

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._

_This wiki is regenerated from the app itself; edits made here are overwritten._
