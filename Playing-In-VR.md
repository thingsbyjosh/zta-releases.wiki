# Playing in VR

The same career run from inside the headset: the app is drawn as a floating panel in front of you, you click it by looking at it or pointing at it, and it steps aside when you drive.

## The switch that puts you in VR is not the one called VR overlay panel

These two get mixed up constantly, so start here.

**Game launch mode** is the one that puts you in VR. Set it to **VR** and **Play** starts Automobilista 2 in virtual reality. Left on **Flat**, the game opens on your monitor no matter what else you change.

**VR overlay panel** decides one thing only: whether the app is drawn inside the headset. Turn it off and the game still runs in VR exactly as before — the app simply stays on your monitor and you lift the headset to use it. Your career, your grids and your results are identical either way. The switch describes itself: *Show a floating panel with the app inside the headset when you play in VR, with a pointer to click on it. Works the same on SteamVR and on Oculus. It deploys in the menus and retracts while you drive. Takes effect the next time you launch the game.*

Both live on the **Play** screen, under the button. The row reads **Game launch mode** with **Flat** and **VR**; pressing **VR** opens a block underneath with the runtime, the panel switch, its size, its distance and its confirm key. **Settings** → **App preferences** has a **Game launch mode** row too, but there it is four flat buttons — **Flat**, **SteamVR**, **Oculus VR**, **Choose in Steam** — and nothing about the panel. The panel and its settings exist only next to **Play**.

## Picking a runtime

With **VR** selected, **VR runtime** offers three, each with its own line:

| Option | What the app says about it |
|---|---|
| **SteamVR** | **Any headset — recommended**, tagged **Experimental** |
| **Oculus VR** | **Native Meta/Oculus (Link) — lower latency**, tagged **Experimental** |
| **Choose in Steam** | **Opens Steam's launch picker — OpenXR, motion rigs, OpenComposite** |

If you play through OpenComposite (with Virtual Desktop's VDXR, PimaxXR, WMR or Meta's OpenXR), the mod detects it by itself: pick **SteamVR** or **Oculus VR** as usual, the game starts straight into OpenComposite, and the panel is in your headset.

This choice tells Steam how to start the game. It does not fully decide which path the game then renders through: on a Quest, a cable session and a wireless session can end up on different paths from the same option. That is fine. There are two versions of the headset panel, one for each path, and the app hands over to whichever your session is actually using. From inside the headset you cannot tell them apart, and you are not supposed to have to.

**Choose in Steam** is the exception worth knowing about. It hands the decision to Steam's own launch window, which is the only route to AMS2's OpenXR entry — the one motion-rig compensation tools need. Because the app cannot know what you clicked in that window, it arms nothing in the headset for that mode: no panel, no on-screen keyboard, no race-launch screen. It also means **Play** can sit on **AMS2 didn't start in time.** while Steam's picker waits for an answer nobody gave it. Answer the picker and the app links up anyway.

## Being linked and having a panel are two different things

**Connected** on the **Play** screen means the app and the game found each other. It says nothing about the headset, so **Connected** with an empty headset is not a contradiction.

The panel starts when you press **Play**, not when you open the app. That is deliberate: opening the app before you put the headset on would find no headset, fail once, and leave you with nothing for the rest of the session. So the order that works is the natural one — press **Play**, then put the headset on while AMS2 loads. It keeps looking for about two minutes.

If it still never appears, **Settings** → **Support** → **View log** names the reason in plain words rather than leaving you to guess between causes that look identical from inside a headset: the panel switch was off, there is no SteamVR on this PC, the runtime is one it cannot attach to, or the in-game panel took over instead.

## Panel size, distance and the key that clicks

Under the panel switch, **Panel size** and **Distance** are shown in metres with a **−** and a **+**. They start at **2.8 m** wide and **1.50 m** away, and the buttons grey out at the ends: from 1.2 m to 5.0 m wide, from 0.75 m to 4.00 m away. With the headset on you can watch the panel change as you press them, because these two apply immediately rather than on the next launch. They move the SteamVR version of the panel; on the one the mod draws inside the game they are not wired up yet.

**VR confirm key** is the key that acts as the click, whether you are aiming with your gaze or with a controller. It starts as **M**. You can also confirm with a button on your wheel, button box or pad, which works next to the key. Press **Change**, the button becomes **Press a key…**, and the next key you press becomes it. Pick one Automobilista 2 also uses — Enter, Space, Esc, Backspace — and a warning appears beside it: **{key} also confirms in AMS2. Pressing it will probably do something besides the click.** Nothing is blocked, but one press then does two things at once, and people end up in the game's Options wondering why. This one takes effect the next time you launch the game.

## When the panel appears, and when it will not

You do not have to manage it. It deploys while you are in the game's menus and retracts while you are driving.

While you are actually on track it never appears, and nothing brings it back — not the key, not the controller. That is a hard rule rather than an oversight: a screen hanging in front of you at 200 km/h is not a feature.

There is a middle case. Once a race weekend of ours is open — you are in the garage, in the pits, reading qualifying times — those are the game's menus, but the panel deliberately stays away, because in flat play the app is minimised for that whole stretch too. **Insert** brings it out there and hides it again, and on the SteamVR panel the menu button on your controller does the same. Think of it as the headset's version of an Alt+Tab: it works in the menus, it never overrides the on-track rule, and it hands control back to the automatic as soon as you change context.

After the race the panel returns by itself with your result. You do not have to summon it.

It also goes away for good if you close the app, because what you are looking at is a live copy of the app's own window. There is nothing to copy once the app is gone, so it is withdrawn rather than left hanging over your game as a frozen photograph.

Being a copy of that window means the top bar comes with it. Under your name the corner shows **RATING** with a four-digit number, which is your Rating. Reputation points are a separate number, shown as **REP** on **Results**.

## Pointing, clicking, typing

Two ways to aim, and you do not choose between them. Move a controller and its laser takes over, with SteamVR drawing the beam and its dot for you. Leave the controllers alone for a moment — which is what happens when both hands are on a wheel — and aiming passes to your gaze: a white ring marks where you are looking, and it fills in the instant the confirm key registers, so you can tell a click that went out from one that did not.

Either way, the confirm key is what clicks. The trigger alone is not enough on the SteamVR panel, because the game holds the input focus there; the key works on both, which is why there is only one gesture to learn.

Long screens scroll three ways. The stick on a controller scrolls whatever list you are pointing at; the scrollbar itself can be grabbed — point at it, hold the click and move; and two arrows sit against the right edge of the app, appearing only when there is something to scroll and going dim at each end. In gaze mode you can scroll by looking at one of them. Dropdowns — the date fields when you create a driver, for instance — open inside the window with large rows, so they can be hit with a laser.

Click a text field and an **On-screen keyboard** opens along the bottom: letters, digits, **⇧** for one capital, **⌫**, and **space**, **clear** and **done**. The field being typed into is outlined in colour, because with the app in the background there is no blinking cursor to tell you where the letters are going. There is no Ñ and there are no accents, on purpose — fewer keys is fewer places to miss with your eyes. Use it for your driver name, your team name, a profile name or the livery search box.

## Launching a race with the headset on

The order is always the same, and knowing it is what stops you touching something you should not.

First the amber **Hands off for a few seconds**: *We're about to walk through Automobilista 2's menus and write your race into Custom Race. The game can't tell our clicks from yours while that happens, so give us a few seconds.* In VR it lists three things instead of two — *Don't touch the mouse, keyboard or wheel until you see ALL SET on screen*, *Don't Alt+Tab by hand either*, and the one that only matters in a headset: *In the headset, try not to rest your eyes on one spot: Automobilista 2 fires the pointer where you look if you hold still long enough, and that counts as a click on whatever is under it.*

That screen blocks nothing. It counts down on its own button — **Continue · 5** — and releases by itself whether you press it or not. **Don't show this again** hides it for good, and **Settings** → **App preferences** → **Pre-race reminder** brings it back.

Then the panel goes opaque with **Setting up your race…**, a spinner, the line *Don't change the settings we've configured for this race.*, and the full list of what is being written: **RACE**, **RIVALS**, **AI DIFFICULTY**, **WEATHER**, **START TIME**, **START**, **PIT RULES**, **PRACTICE / QUALI**, **CAR** and **TRACK**. Anything the mod is not forcing reads **Not forced**, anything you decided in **Settings** reads **Your setup**. In flat play the game's own window is covered by the same screen; in a headset that cover never reaches you, so the panel does the covering instead.

Then the verdict, in one of three forms:

- **ALL SET** — *Your race is configured. Some of it will not show here until the race loads, so do not worry if something looks wrong: leave it and hit Start.*
- **CHECK THE SETUP** — *We could not apply everything. Check this before hitting Start:*, followed by the groups that did not land. **CAR** or **TRACK** in that line means the race being set up is not the one your calendar says it is, and it is worth backing out.
- **SHARED MEMORY OFF** — *This race will NOT be scored: the mod cannot see it start or finish.*, with the fix underneath: *AMS2 > Options > System > Shared Memory = "Project CARS 2", then restart the game*. This one beats the other two, because it makes the whole race pointless.

A few seconds later the panel steps aside on its own and leaves you looking at Automobilista 2, with **Race launched** — *Drive in Automobilista 2. This panel steps aside now and comes back on its own with your result once the race settles.* — then **Waiting for the race to finish…** and a **Back** button if you change your mind before you drive. Take **Back** and the panel goes back to deciding for itself.

If the setup never confirms — the attempt was aborted, or the game never answered — the panel steps aside anyway after about forty seconds, rather than sitting on top of the **Start** button where you could never reach it.

## Why the app stops jumping to the front

**Auto-switch focus** normally brings Automobilista 2 forward when a race starts and brings the app back when it ends. With the headset panel switched on it is deliberately suppressed: pulling focus away from the game in VR can stall its loading, and you have the panel in front of you anyway, so there is nothing to switch to. The panel replaces the switching.

So if you are in VR, the panel is on, and you find yourself Alt+Tabbing on the desktop, the fix is to pick one of the two:

- Use the panel. **Insert** deploys and hides it in the menus, and it comes back with your result on its own. You should not need the desktop at all.
- Or set **VR overlay panel** to **Off**. With it off, a VR launch behaves exactly like a flat one: the app comes to the front when the game reaches its menu, in whichever window mode you left it, and steps aside when a race starts. That needs **Settings** → **App preferences** → **Auto-switch focus** on **Automatic**, which is where it starts.

Those are the only two states. There is no combination where the panel is on and the desktop window also plays musical chairs.

## Starting the game in VR without the app

Not for a career. The mod's overlay file only sits in your game folder while the app is open, and Automobilista 2 reads it when it starts — so launching the game from Steam, a shortcut or the game folder gives you plain AMS2 in VR: no career, no grids of yours, no result recorded. There is no setting that changes this and no way to attach afterwards.

What you can choose is how it starts. **Choose in Steam** hands you Steam's own launch window, so you pick the entry point yourself while the app still puts its file in place first and links up afterwards. That is the supported way to reach AMS2's OpenXR mode.

## If something looks wrong

- **"The app says Connected but nothing shows in the headset"** - **Connected** is about the app and the game finding each other; it says nothing about the panel. Press **Play** and put the headset on while AMS2 loads, since the panel comes up with the game and keeps looking for about two minutes. If it never appears, **Settings** → **Support** → **View log** names the reason.
- **"I turned VR overlay panel on and the game still launched flat"** - that switch never launches anything. **Game launch mode** has to be **VR**.
- **"I turned the panel on with the game already running and nothing happened"** - it is read at launch. So is the **VR confirm key**. Relaunch from **Play**.
- **"I picked Oculus VR but it seems to be going through SteamVR"** - the option tells Steam how to start the game; the path it ends up rendering through also depends on how your headset is connected. Both paths are covered, so the panel works either way.
- **"The panel is gone and Insert does nothing"** - if you are on track, that is the rule and nothing overrides it. In the menus of a race weekend that is still open, press **Insert** again, or your controller's menu button; if neither works, the panel switch was off for this launch.
- **"Panel size and Distance do nothing"** - they move the SteamVR panel. On the panel the mod draws inside the game they are not wired up yet.
- **"The panel is showing a still image and clicks land one behind"** - that is the picture going stale rather than the pointer misbehaving. Check the app is still open and not minimised, then relaunch from **Play**; if it repeats, report it with the log attached.
- **"I click a text field and no keyboard appears"** - the on-screen keyboard is armed for **SteamVR** and **Oculus VR** launches only, not for **Choose in Steam**. Check which one is selected on the **Play** screen.
- **"Pressing my confirm key opens something in AMS2"** - you picked a key the game also uses, and the warning under it says so by name. Press **Change**, pick a letter, then relaunch.
- **"I keep clicking things by accident just by looking at them"** - that is Automobilista 2's own gaze pointer. **AMS2 gaze click**, next to the VR settings, decides whether it does: it is off by default and applied when the game launches.
- **"I'm stuck on the hands-off screen"** - it is a countdown, not a gate. It releases by itself after a few seconds and **Continue** skips it. If what you are stuck on says **Setting up your race…** instead, that is the next screen along and it clears with a verdict; if the setup never confirms, the panel steps aside anyway after about forty seconds and leaves you at the game.
- **"The panel warns me that Shared Memory is off"** - the race will not be scored at all. Fix it before you press Start: **AMS2 > Options > System > Shared Memory = "Project CARS 2"**, then restart the game.
- **"The app never comes to the front in VR and I keep Alt+Tabbing"** - that is on purpose while the headset panel is on. Use the panel, or set **VR overlay panel** to **Off** to get the flat behaviour back.
- **"I launched from Steam in VR and the app never connected"** - the app has to start the game. Use **Play**, and **Choose in Steam** if you need to pick the entry point yourself.
## See also

- [[VR-Troubleshooting]]
- [[Navigating-Without-A-Mouse]]
- [[Linking-With-AMS2]]
- [[Required-AMS2-Settings]]
- [[Settings]]
- [[Your-First-Race-Start-To-Finish]]
- [[Glossary]]
- [[Troubleshooting]]

---

**English** · [Español](ES-Playing-In-VR) · [Português](PT-Playing-In-VR) · [Italiano](IT-Playing-In-VR) · [Deutsch](DE-Playing-In-VR) · [Français](FR-Playing-In-VR) · [Русский](RU-Playing-In-VR) · [한국어](KO-Playing-In-VR)

_Zero to Apex 0.8.3 - page reviewed 2026-12-22._

_This wiki is regenerated from the app itself; edits made here are overwritten._
