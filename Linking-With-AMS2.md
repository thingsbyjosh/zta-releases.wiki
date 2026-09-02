# Linking with AMS2

Zero to Apex runs inside Automobilista 2. Until the two are joined up you get the **Play** screen and nothing else: no tabs, no career. The app makes that link itself, every time, from the **Play** button.

## The app has to start the game

Press **Play** and the button reports each step as it happens: **Launching AMS2…**, **Waiting for AMS2…**, **Linking with AMS2…**, **Connecting…**. Behind those words the app puts its overlay file into your Automobilista 2 folder, starts the game through Steam, waits for the game to appear, and then stays in conversation with it for as long as you play.

The order is the whole point, and the app says so itself when it has to restart the game for you: **AMS2 is already open. Windows only reads the overlay file when the game starts, so it has to be restarted. Any race in progress will be lost.** A game that is already running cannot be joined afterwards. There is no second way in.

Under the button, **Game launch mode** decides how the game is started: **Flat** or **VR**. Choosing **VR** opens the runtime list below it — **SteamVR**, **Oculus VR**, **Choose in Steam** — along with the headset panel settings.

## Starting AMS2 yourself will not link, and there is no setting for it

That file is `dinput8.dll`, and it goes next to the game's executable. The app copies it there when you press **Play** and takes it back out when you close the app; if the app was killed rather than closed, the leftover copy is cleared the next time it opens. With it gone, launching Automobilista 2 from Steam, from a desktop shortcut or from the game folder gives you plain AMS2: no career, no grids of yours, no result recorded. No setting changes that. Always go through **Play**.

Two side effects of that housekeeping are worth knowing. If you already had a `dinput8.dll` of your own from another mod, yours is moved aside before ours goes in and put back when ours comes out, so the two never overwrite each other. And Windows will not let the app delete a file the game still has open, so closing the app with AMS2 still running makes the app wait for the game to quit first. That wait runs out after about half a minute. If the game outlasts it the file stays where it is until the next time you open the app — and in that gap, starting AMS2 yourself does load the mod, with no app for it to talk to.

There is one case where the app deliberately joins a game it did not start. Close the app and leave AMS2 running, and the mod is still loaded inside the game: opening the app again links straight back to it. That is the only thing the line under the button means by **Start AMS2 or press Play to link up.** From a cold start, with the game folder clean, starting AMS2 yourself links nothing.

## What each state on the Play screen means

| What the screen says | What is going on | What to do |
|---|---|---|
| **Play** | Nothing is linked yet this session. | Pick a career slot, then press it. |
| **Launching AMS2…** → **Waiting for AMS2…** → **Linking with AMS2…** → **Connecting…** | The normal sequence. | Wait. On a first launch the button stays greyed out until it finishes. |
| **Reconnect** | You were linked and the link dropped. | Press it. If the game is gone it is launched again. |
| **AMS2 has closed. Press Reconnect to launch it again.** | The game process is no longer there. | Press **Reconnect**. |
| **AMS2 is running but not linked to the app.** | The game is alive but has not answered yet. | Read the next paragraph before you press anything. |
| **AMS2 didn't start in time.** | The game did not appear inside the waiting period. | See below. It is not final. |

The **not linked** state deserves care, because it shows up during perfectly normal launches. The app decides the game is unlinked about ten seconds after the game process appears without answering, and Automobilista 2 takes far longer than that to reach its main menu. Seeing it while the game is still on its loading screens means nothing is wrong. Leave it alone: the moment the game answers, the screen switches to the app by itself. Only treat it as real if AMS2 has been sitting at its own main menu for a while.

That message still ends with *Press Link to attach*. There is no Link button any more; the button under it reads **Restart AMS2**, and pressing it is a two-step affair on purpose. The first press only explains itself — **AMS2 is already open. Windows only reads the overlay file when the game starts, so it has to be restarted. Any race in progress will be lost.** — and turns into **Yes, close and restart**. Nothing closes until you press that second one.

## "AMS2 didn't start in time"

The app gives the game about two minutes to appear before it says this. It means the game never appeared, so it is not about the mod's own files: security software holding those stops the app earlier, on **Launching AMS2…**, and the game is never asked to start. The usual causes are all Steam-side:

- Steam is updating the game, or building shaders. The first launch after an AMS2 patch is the slow one.
- The launch mode is set to **Choose in Steam**, so Steam has opened its own launch picker and is waiting for you to answer it. The app cannot answer it for you.
- The launch was cancelled or dismissed in Steam while the app kept counting.
- The game is on a slow disk and was starting from cold.

The message is not the end of the attempt. The app keeps listening after it appears, so if AMS2 is still loading, do nothing: when the game finally answers, the app opens on its own.

Do not press **Play** again to hurry it along. With AMS2 already running, **Play** closes the game and starts it over, and here it does that without asking, because the confirmation only exists in the **not linked** state. You would throw away the loading you already paid for.

## When the link is blocked rather than slow

Two things stop a launch before the game ever opens, and they look nothing alike.

The first has no message. The app has to get `dinput8.dll` into your game folder before it starts anything, and if that step fails the button stays on **Launching AMS2…** and Steam is never called. Nothing else changes on screen, so a button that has been saying **Launching AMS2…** for a minute with no Steam window is the symptom. Security software quarantining that file is the usual cause: restart the app, then check Windows Security under Virus & threat protection, in Protection history, for anything of ours that was quarantined; if it was, reinstall from the official release and report the file to your security provider as a false positive. The other cause is AMS2 refusing to close after you confirmed a restart, since the app cannot overwrite a file the game is holding — it waits about fifteen seconds for the game to go, then stops there. Close the game from Windows and press **Play** again. Either way the failure is written out in the support log.

The second is a panel. **AMS2 version not supported** is the compatibility gate, and it replaces the career slots and the button entirely, stopping the launch before the game is touched: *Running on an unvalidated build can crash the game.* It names your version and the ones this build was validated against, and offers **Check for a mod update** — usually the right answer, since an AMS2 patch is normally followed by a mod update — or **Continue anyway (at your own risk)**, which launches regardless.

If you take that risk and the game turns out to be a build the mod does not know, you land in the app with everything readable but nothing launchable. The **Session** panel on **Hub** says it in full: **Safe mode: this AMS2 build is not supported; game actions are disabled.** It never shows on the Play screen, because by then you are already inside the app.

## Once you are linked

The tabs, your balance and your name appear along the top. The **Session** panel on **Hub** shows the chip **Connected** and the line **AMS2 is running and attached. Switch to the game window to drive.**

When AMS2 reaches its main menu the app brings itself to the front, in whichever window mode you left it in. That is **Auto-switch focus**, under **App preferences** in **Settings**, set to **Automatic**; switch it to **Manual** and you drive the windows yourself. In VR with the headset panel switched on the app deliberately does not steal focus, because taking focus away from the game there can stall its loading.

One thing in that top bar is mislabelled. Under your name sits **REP** followed by a four-digit number. That number is your **Rating**, not your reputation points — it is the same figure the **Rating** panel on **Hub** shows, and you can hold the two side by side to check. The label is in the wrong place and it will be corrected; until it is, read that corner as your Rating. Your reputation points are the two- or three-digit number in **Market**, under **REPUTATION**.

Two banners can appear across the top once you are linked, and both are about the link rather than about your career. **Shared Memory disabled in AMS2** means the mod cannot read your results at all, and it carries the exact fix. **The grids on track are out of date** means drivers have changed seats since the game started; AMS2 only reads grids when it launches, so the banner offers **Restart AMS2 now**, which closes and relaunches the game for you, and **Dismiss** if you would rather race the old line-ups.

Closing the app while the game is open asks **Close AMS2 too?**, with **Close both**, **App only** and **Cancel**.

## If something looks wrong

- **"It says AMS2 is running but not linked, and the game is still on the loading screen"** - that is the app not having heard from the game yet. Wait until AMS2 is actually at its main menu before believing it, and do not press **Restart AMS2** in the meantime.
- **"It told me to press Link and there is no Link button"** - the wording is out of date. The button under that line is **Restart AMS2**, and it asks for confirmation before closing anything.
- **"I launched the game from Steam and the app never connected"** - the app has to start the game. `dinput8.dll` goes into your game folder when you press **Play**, and Windows only reads it while the game is starting, never after. Close AMS2 and press **Play**.
- **"It timed out, and I had the antivirus off and everything"** - **AMS2 didn't start in time.** is not about the mod's files: it means Steam never got the game running inside two minutes. Steam being busy, a launch picker waiting for an answer, or a launch that was cancelled. Leave the app open and do not press **Play** again: it links itself when the game finally answers.
- **"It sits on Connecting… forever"** - it does not stay there long. Within a few seconds it turns into either **AMS2 has closed. Press Reconnect to launch it again.** or **AMS2 is running but not linked to the app.**, and each of those has its own row in the table above. If it does sit there, the game is answering slowly rather than not at all — in VR especially, where the engine can take around fifteen seconds longer to reply.
- **"Two copies of the game were open and neither one linked"** - only one game at a time can hold the link, and the app talks to whichever copy claimed it first. The other runs with no link at all. Close every copy of AMS2, then press **Play** once.
- **"Play does nothing and the button stays greyed out"** - if it still reads **Play**, no career is selected, and the line underneath says **Pick a career, or create one, to start**. If it reads **Launching AMS2…** and Steam never opens, `dinput8.dll` could not be put in place — either something quarantined it or AMS2 would not close. See the section above.
- **"It worked yesterday and today it will not link"** - if AMS2 updated overnight you get **AMS2 version not supported** instead of a link. Use **Check for a mod update**.
- **"The app cannot find my game"** - the game folder is chosen once, in the first-run wizard, under **Finding Automobilista 2** → **Game installation**. Detection reads Steam's own library list, so the game can sit on any drive, but only if Steam itself was installed where Steam puts it. Otherwise you get **Not found** and pick the folder with **Choose folder…**.
- **"I need to send this to someone"** - **Settings** → **Support** → **View log** opens the folder with the two files to attach. Every launch attempt, every path the app found or failed to find, and every dropped link is written there.

## See also

- [[Installing]]
- [[Requirements-And-Compatibility]]
- [[Required-AMS2-Settings]]
- [[Playing-In-VR]]
- [[VR-Troubleshooting]]
- [[Troubleshooting]]
- [[Reporting-A-Bug]]
- [[Glossary]]

---

**English** · [Español](ES-Linking-With-AMS2) · [Português](PT-Linking-With-AMS2) · [Italiano](IT-Linking-With-AMS2) · [Deutsch](DE-Linking-With-AMS2) · [Français](FR-Linking-With-AMS2) · [Русский](RU-Linking-With-AMS2) · [한국어](KO-Linking-With-AMS2)

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._

_This wiki is regenerated from the app itself; edits made here are overwritten._
