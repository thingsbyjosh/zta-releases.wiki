# VR troubleshooting

What to check when the headset stays empty, when a race comes out half-written, or when your rig tooling stops working the moment you launch from the app.

## Connected in the app, nothing in the headset

**Connected** on the **Play** screen means one thing only: the app and the game found each other. The panel inside the headset is a separate machine, with its own switch, its own conditions and its own ways of failing. **Connected** with an empty headset is not a contradiction. It means the half that carries your career is working and the half that draws it in front of you is not.

Give the link a moment before you assume anything. In VR the engine takes roughly fifteen seconds longer to answer than on a flat launch, because the game is still loading while the app is asking. During that gap you can see **AMS2 is running but not linked to the app. Press Link to attach.** and it means nothing at all. It clears itself.

Then work down this list. The first two account for most of it.

**Press Play first, then put the headset on.** The panel starts when you press **Play**, not when you open the app. That order is deliberate: an app opened before the headset is on finds no headset, fails once, and would leave you with nothing for the rest of the session. Tied to **Play**, the natural order becomes the right one — press it, then put the headset on while Automobilista 2 loads. The app keeps looking for about two minutes after you press.

**The switch is read at launch.** Next to **Play**, **Game launch mode** must be on **VR**, which opens the options block underneath, and **VR overlay panel** in that block must read **On**. Its own description ends with the part people miss: *It deploys in the menus and retracts while you drive. Takes effect the next time you launch the game.* Turning it on with the game already running changes nothing until you launch again. The same is true of **VR confirm key**.

**Choose in Steam arms nothing in the headset.** Of the three entries under **VR runtime**, only **SteamVR** and **Oculus VR** put anything in your headset. **Choose in Steam** hands the decision to Steam's own launch window, and since the app cannot know which entry you picked there, it arms none of the headset machinery: no panel, no on-screen keyboard, no race-setup screen. That is the mode for motion rigs, and it has its own section below.

**Leave the app open and unminimised.** What you see in the headset is a live copy of the app's own window. Close the app with the game running and the panel is withdrawn on purpose, rather than left hanging over your race as a frozen photograph.

**Then read the log.** **Settings** → **Support** → **View log** carries one line for each reason the panel did not start: the switch was off in your preferences, there is no SteamVR runtime on this PC, the runtime is one it cannot attach to, or the in-game panel took over instead. Four causes that are identical from inside a headset, named one at a time. Read it before you start swapping runtimes.

## Quest 3: the runtime button does not decide which panel you get

There are two panels behind that one switch. One is drawn through SteamVR by the app. The other is drawn by the mod inside the game, and it is the one you get when the game is running the native Meta/Oculus route. You do not choose between them, and from inside the headset they look the same: same switch, same confirm key, same picture.

Which one you get is decided by what the game actually loaded, not by the button you pressed. On a Quest 3 that matters, because the same button goes both ways depending on how the headset is connected: over Link the game commonly loads the native route, while the same headset over Steam Link or Virtual Desktop goes through SteamVR. So the app asks the game rather than trusting the button, and when the in-game panel is alive the SteamVR one shuts down instead of fighting it for the same space.

What the runtime button really decides is how Steam starts the game. **SteamVR**, hinted *Any headset — recommended*, asks Steam for the game's SteamVR launch entry. **Oculus VR**, hinted *Native Meta/Oculus (Link) — lower latency*, asks for its Oculus one. Both carry the **Experimental** tag. So if the symptom is that the game does not come up in VR at all — rather than the panel missing inside a working VR session — that pairing is the thing to change: relaunch with the other one and see which entry your transport accepts.

There is a tell for which panel you ended up with. Press **−** and **+** on **Panel size** or **Distance** with the headset on. If the panel moves while you watch, you are on the SteamVR one. If nothing happens, you are on the panel the mod draws inside the game, where those two are not wired up yet. The switch and the **VR confirm key** work on both.

## OpenComposite: the panel is skipped on purpose

If OpenComposite is your active OpenVR runtime, the app checks before it touches the runtime at all and does not start its SteamVR panel. The game still runs in VR, the link still works, your career still records. The app simply stays on the monitor, and writes the reason to the log.

That check exists because there is no polite failure available here: asking that runtime for an overlay ends the app's process outright. It reached us as *AMS2 opens in VR fine, but the app closes when I click OK*. Detecting it first and standing aside is the whole fix, so if that is the crash you remember, this is what replaced it.

Only the runtime that is currently active counts. Having tried OpenComposite once and gone back to SteamVR does not block anything.

You have two ways forward:

- Point your active runtime back at SteamVR with OpenComposite's own switcher, launch again, and the panel comes back.
- Or keep OpenComposite and set **VR overlay panel** to **Off**. That is not a downgrade to nothing. With the panel off, the app behaves exactly as it does in flat play: it comes to the front when the game reaches its menu, steps aside the moment your race launches, and comes back with your result. That is **Auto-switch focus** in **Settings** → **App preferences**, and it is only suppressed while the headset panel is on, because pulling focus from the game in VR can stall its loading.

## Motion rigs, and AMS2's OpenXR mode

Motion-compensation tooling hooks the game's OpenXR mode. Neither **SteamVR** nor **Oculus VR** starts that mode — they ask Steam for the SteamVR and the Oculus entries — which is why a rig that compensates perfectly when you start Automobilista 2 from your Steam library goes dead the moment you start it from the app. Nothing is being blocked. The game is running a different mode from the one your tooling is watching.

The route is **VR runtime** → **Choose in Steam**, hinted *Opens Steam's launch picker — OpenXR, motion rigs, OpenComposite*. Press **Play**, Steam shows you the same launch window you get from your library, you pick the OpenXR entry, and your rig works as it always did. The app still puts its file in place first and still links up afterwards, so the career side is unaffected.

Two things come with that choice. The app arms nothing inside your headset, for the reason above. And **Play** is now waiting on you: Steam's window is open, the app is counting, and if you leave the picker unanswered long enough you get **AMS2 didn't start in time.** That message is not the end of the attempt — answer the picker, and when the game finally comes up the app links itself.

There is no way to start the game yourself and attach afterwards, in VR or flat. The app has to be the one that launches it.

## A race that comes out half-written

This is the one that looks like the mod misbehaving and is almost always a window.

Your race is written into Automobilista 2's own Custom Race by walking the game's menus, and those synthetic clicks are only dispatched while the game's own desktop window is in the foreground. The mod pulls that window forward itself and waits about five seconds for the focus to land before going ahead anyway. In VR that step is fragile, because the desktop mirror is the window nobody is looking at: it sits behind the app, or minimised, or you click something else while the setup runs. Clicks that land elsewhere are lost, and the race gets built from whatever the menu happened to be showing.

**OpenXR makes it worse, and that is worth understanding.** The display setting the first-run wizard checks and fixes is the one the game uses for its desktop window, and it is the only one the app touches. A VR launch — **SteamVR**, **Oculus VR** or OpenXR through the picker — builds its window from the game's own VR display settings, which the app neither reads nor writes. So a green **Display requirement** in the wizard promises nothing about the window a VR launch produces, and a mirror window that is never properly drawn is exactly the condition that leaves the writes half-landed.

You can see the outcome before you commit to it. The panel shows **Setting up your race…** with the list of what is going in, then a verdict:

- **ALL SET** — *Your race is configured. Some of it will not show here until the race loads, so do not worry if something looks wrong: leave it and hit Start.*
- **CHECK THE SETUP**, in amber — *We could not apply everything. Check this before hitting Start:* — followed by the groups that did not make it, named as the setup list names them: **RACE**, **RIVALS**, **AI DIFFICULTY**, **WEATHER**, **START TIME**, **START**, **PIT RULES**, **PRACTICE / QUALI**, **CAR**, **TRACK**.

**CAR** or **TRACK** in that line means the race being built is not the one your calendar says it is. Back out rather than starting it.

So, before you press **Race**: leave the Automobilista 2 desktop window visible and in front, and then keep your hands off it. The amber reminder that runs while it happens says both parts, and in VR it says a third: *Don't touch the mouse, keyboard or wheel until you see ALL SET on screen. One click of yours lands in the same menu and undoes what we just wrote.*, *Don't Alt+Tab by hand either. The app steps aside on its own and comes back when the race is over.*, and *In the headset, try not to rest your eyes on one spot: Automobilista 2 fires the pointer where you look if you hold still long enough, and that counts as a click on whatever is under it.*

That last one is the game's own gaze pointer, a setting in its VR options rather than anything of ours, and it is why a race can be undone by somebody who touched nothing at all.

If you dismissed the reminder with **Don't show this again**, it comes back from **Settings** → **App preferences** → **Pre-race reminder**.

## The pointer sliding out of the game window

The symptom is unmistakable: you click into Automobilista 2, and a few seconds later focus flicks and your pointer is out of the game window again.

That is the game not running in borderless. It is a flat-screen requirement rather than a VR one — the app covers the game window in management mode and hands focus back when a race starts, and neither works on a window the game owns exclusively. VR players hit it more often anyway, for the reason in the section above: the wizard's check only ever looked at the desktop-window side, and a VR launch does not read that setting.

The check also runs once, in the wizard, and never again. Switch back to fullscreen months later and nothing tells you; you find out through the pointer. [[Required-AMS2-Settings]] has the wizard's side of it, including **Fix it for me** and **Re-check**.

## Shared Memory, read from inside the headset

The warning that matters most in VR is the one that makes the whole race pointless. On the panel, in amber, before you press Start: **SHARED MEMORY OFF** — *This race will NOT be scored: the mod cannot see it start or finish.* — with the fix underneath: *AMS2 > Options > System > Shared Memory = "Project CARS 2", then restart the game*.

It outranks **CHECK THE SETUP** on that screen because it is the one that cannot be salvaged. You can drive a race with the wrong pit rule and still bank the result; a race the mod never saw does not exist. The restart is part of the setting — the game only opens that channel when it starts.

## The panel leaving, and when that is correct

Three of the ways the panel disappears are not faults.

It never shows while you are driving, and nothing overrides that — not the confirm key, not the controller. Once your race has launched and until you are back at the game's main menu, the automatic rule keeps it retracted even in the game's own in-event menus, because those are still your race. The confirm key does bring it back there if you want it, which is the headset's version of an Alt+Tab.

It steps aside a few seconds after your race is configured, and says so as it goes: **Race launched** — *Drive in Automobilista 2. This panel steps aside now and comes back on its own with your result once the race settles.* — then **Waiting for the race to finish…** and a **Back** button. When the race settles it returns by itself.

And it steps aside anyway, after about forty seconds, if the setup never confirms — an aborted attempt, or a game that never answered. That is on purpose too: a panel parked over the **Start** button you can never reach would be worse than no panel.

## One label on the panel to read carefully

The panel is a copy of the app window, so the top bar comes with it, mistake included. Under your name the corner shows **REP** followed by a four-digit number. **That number is your Rating, not your reputation points.** The label is in the wrong place and it will be corrected. Until then, read that corner as your Rating; your reputation points are the two- or three-digit number in **Market**, under **REPUTATION**.

## If something looks wrong

- **"The app says Connected but there is nothing in my headset"** - the link and the panel are separate things. Check that you pressed **Play** with **Game launch mode** on **VR**, that **VR overlay panel** reads **On**, and that **VR runtime** is **SteamVR** or **Oculus VR** rather than **Choose in Steam**. Then **Settings** → **Support** → **View log**, which names the reason.
- **"I turned the panel on while the game was running and nothing happened"** - it is read at launch. So is the **VR confirm key**. Relaunch from **Play**.
- **"Quest 3: it works on the cable and not wirelessly"** - or the other way round. The runtime button only decides how Steam starts the game; the panel you get is decided by what the game loaded, and Link and Steam Link do not load the same thing. Both are covered, so start by reading the log rather than by changing the button.
- **"I picked SteamVR but the game never opened in VR"** - that is the launch entry, not the panel. Relaunch with **Oculus VR** and see which entry your transport accepts.
- **"Panel size and Distance do nothing"** - they move the SteamVR panel only, and they move it while you watch. If nothing moves, you are on the panel the mod draws inside the game, where those two are not wired up yet.
- **"Nothing in the headset, and I use OpenComposite"** - the panel is skipped there on purpose, because asking that runtime for an overlay would close the app. Switch your active runtime back to SteamVR, or set **VR overlay panel** to **Off** and use the desktop flow, which then behaves exactly like flat play.
- **"The app used to close when I clicked OK with OpenComposite"** - that was the same cause, and it is detected before the runtime is touched now.
- **"My motion rig compensates when I start the game from Steam but not from the app"** - your tooling watches the OpenXR mode, and neither VR runtime option starts it. Use **VR runtime** → **Choose in Steam** and pick the OpenXR entry in Steam's own window. Nothing goes in the headset in that mode.
- **"Play said AMS2 didn't start in time, and Steam had a window open"** - that window is Steam's launch picker waiting for an answer. The app cannot answer it, and it keeps listening after the message.
- **"CHECK THE SETUP, and the car or the track is wrong"** - the game's desktop window was not in front while the setup ran, or something got clicked during it. Back out rather than starting that race, put the Automobilista 2 window in front, and launch again.
- **"I set borderless in the wizard and races still come out half-applied in VR"** - the wizard reads the desktop window's display setting. A VR launch builds its window from the game's own VR display settings, which the app does not touch.
- **"The mouse slides out of the game window after a few seconds"** - Automobilista 2 is not in borderless. The wizard's check runs once and only covers the desktop side, so a green tick from months ago proves nothing now.
- **"I clicked nothing and the race was still wrong"** - the game's own gaze pointer fires where you look if you hold still long enough. Keep your eyes moving until you see **ALL SET**.
- **"The race did not count"** - the panel would have shown **SHARED MEMORY OFF** before you pressed Start. Set it in the game's options and restart the game once.
- **"The panel vanished the moment the race started"** - correct behaviour. It comes back on its own with your result. To see it mid-weekend, press your confirm key.
- **"The panel is showing a frozen picture of the app"** - it is a live copy of the app window, so check the app is still open and not minimised.
- **"The corner of the panel says REP and that number looks like my rating"** - it is your Rating. The label is wrong and will be corrected. Your reputation points are in **Market**, under **REPUTATION**.

## See also

- [[Playing-In-VR]]
- [[Navigating-Without-A-Mouse]]
- [[Required-AMS2-Settings]]
- [[Linking-With-AMS2]]
- [[Settings]]
- [[Pre-Race]]
- [[Known-Limitations]]
- [[Troubleshooting]]
- [[Reporting-A-Bug]]

---

**English** · [Español](ES-VR-Troubleshooting) · [Português](PT-VR-Troubleshooting) · [Italiano](IT-VR-Troubleshooting) · [Deutsch](DE-VR-Troubleshooting) · [Français](FR-VR-Troubleshooting) · [Русский](RU-VR-Troubleshooting) · [한국어](KO-VR-Troubleshooting)

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._

_This wiki is regenerated from the app itself; edits made here are overwritten._
