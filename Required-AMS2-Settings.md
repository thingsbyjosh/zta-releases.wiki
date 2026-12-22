# Required AMS2 settings

Two settings inside Automobilista 2 have to be right before a career works: Shared Memory, and the window mode. The rest of this page covers the race settings the mod writes into the game for you, and what in the game can overrule them.

## Shared Memory

In AMS2, open **Options** → **System** and set **Shared Memory** to **Project CARS 2** (not another value). The app also warns you when another program has created that channel but nothing fills it. Then restart the game: it only opens that channel when it starts, so the restart is part of the setting.

That channel is how the mod watches your race. Without it, it never sees the session start and never sees you cross the line, so the race is not scored: no result, no prize money, no XP, no championship points. You still drive it. It just does not count.

You get told in three places, and all three say the same thing:

- In the app, an amber banner across the top: **Shared Memory disabled in AMS2**, with the exact path in it. The app only knows once it is linked to a running AMS2, so the banner shows up after you connect, not before. **Dismiss** hides it for as long as the app stays open, and it comes back until the setting is on.
- In the game, before you press Start, the pill at the top of the screen turns amber: **SHARED MEMORY OFF** — *This race will NOT be scored: the mod cannot see it start or finish.* This one beats every other message that pill can show, because it is the only one that makes the whole race pointless.
- In VR, the same warning in amber on the panel inside the headset, with the path underneath: *AMS2 > Options > System > Shared Memory = "Project CARS 2", then restart the game*.

If races still go unscored after you have set it, open **View log**, on the **Play** screen or in **Settings** → **Support**. The line to look for says the engine has not been able to read Automobilista 2's shared memory for so many seconds while your career race was running, so that race cannot be scored. It ends by asking you to send the log, and that is the right thing to do with it: the setting is already on, and this one is a failure still being chased. [[Reporting-A-Bug]] covers where to send it.

## Borderless, not fullscreen

AMS2 must run in borderless window mode. Not fullscreen, not plain windowed.

The first-run wizard checks it at **Step 3 of 5**, **Display requirement**: *The app covers the game window in management mode, so AMS2 must run in borderless.* If it is already set, you get a green **Borderless is enabled.** and the step is done. If it is not, you get **AMS2 is not in borderless mode.** and two buttons:

- **Fix it for me** writes the setting without you opening the game, and copies the game's display config file (`graphicsconfigdx11.xml`, in your Automobilista 2 documents folder) to a `.bak` beside it first. AMS2 has to be closed: with the game running the button is greyed out and an amber line reads **Close AMS2 first so I can edit the display config.**
- **Re-check** reads the file again, for when you would rather set it yourself in the game's own display options.

**Continue** stays off until that step is green. Along with finding your game, it is the only thing in the wizard you cannot skip.

Here is why. In management mode the app covers the game window, and when you press Race it steps aside: it minimises itself, puts AMS2 in front, and comes back on its own when the race is over. That is **Auto-switch focus**, in **Settings** → **App preferences**. A window the game owns exclusively cannot be covered, and focus cannot be handed back to it cleanly. The usual symptom of getting this wrong is not a crash: focus flicks between the two windows and the pointer slips out of the game a few seconds after you go back to it.

The check runs once, in the wizard. If you switch AMS2 back to fullscreen months later, nothing in the app tells you — you find out through the pointer.

There is no fullscreen mode and no way to turn the requirement off: covering the game window and handing focus back both rest on it.

What the app does not do is sit on top of the game while you drive. With **Auto-switch focus** on **Automatic**, which is how it ships, it is minimised from the moment a race launches until AMS2 is back at its menu. On **Manual** — and in VR with **VR overlay panel** on — it leaves the windows to you, with the controls at the top right.

## What the mod does to your Custom Race

Every race you launch is written into AMS2's own Custom Race. The app walks the game's menus and fills that screen in.

You watch it happen. First **Hands off for a few seconds**: *We're about to walk through Automobilista 2's menus and write your race into Custom Race. The game can't tell our clicks from yours while that happens, so give us a few seconds.* And the rule that comes with it: *Don't touch the mouse, keyboard or wheel until you see ALL SET on screen. One click of yours lands in the same menu and undoes what we just wrote.*

Then the game shows **Setting up your race…** over a list of what is going in: **RACE**, **RIVALS**, **AI DIFFICULTY**, **WEATHER**, **START TIME**, **START**, **PIT RULES** and **PRACTICE / QUALI**. A field you have set to **Inherited** is listed too, with **Your setup** as its value, so you can see it was left alone on purpose. When that cover lifts, the pill tells you how it went:

- **ALL SET** — *Your race is configured. Some of it will not show here until the race loads, so do not worry if something looks wrong: leave it and hit Start.* Take that literally. Several values do not appear on the Custom Race screen until the race loads, and correcting them by hand is how a race that was fine stops being fine.
- **CHECK THE SETUP** — *We could not apply everything. Check this before hitting Start:* followed by the groups that did not land. They are named the same way as on the cover, plus two the cover never lists because they are not settings: **CAR** and **TRACK**. Either of those in that line means the race is not the one your calendar says it is.

**Auto race multipliers**, in **Settings** → **Race setup**, has a row for **Tyre wear** and one for **Fuel usage**, each on **On** or **Inherited**. There is no Off: **On** scales wear and fuel up on shorter races so strategy still matters, full distance stays as it is, and **Inherited** writes nothing so your own Custom Race value applies. Both rows end the same way: *Either way your global setting is restored after each race.*

One thing for afterwards: if you are going online next, close the app and restart the game first.

## Presets, and what Inherited really inherits

Two things can decide race settings instead of the mod, and both look like the mod misbehaving.

**The game's own presets.** A preset filters the track list and writes its own rules into Custom Race — the same screen we write into. It is easy to spot in the game: with one active, the venue list on the track screen is short, and two extra buttons sit under the track photo beside the one that selects the circuit, one applying the preset's default tracks and one turning the preset filter off. Turn that filter off before you launch a race from the app. If a race comes up with a rule or a track you did not choose, this is the first thing to look at.

**Inherited fields.** In **Settings** → **Race setup**, the **Auto or Inherited** block decides field by field who is in charge: *Per field: Auto = the career sets it for you; Inherited = we leave it alone and your own Custom Race setup applies.* The fields are **Start time**, **Time progression**, **Start type**, **Pit rules**, **AI difficulty** and **Practice & qualifying**. The note under the block is the part people skip: *Applies to calendar races. The calibration race, contract trials and special events always use their own setup. Inherited means the game keeps whatever that field was last set to in Custom Race.* That last sentence includes whatever a preset left there the last time you used one. Put a preset and a couple of Inherited fields together and your races come out with somebody else's rules.

One field carries its own exception. **AI difficulty** on **Inherited** hands the AI strength back to the game everywhere except one race: *Gate qualifiers still force maximum AI* — that is the round badged **SUPERLICENSE TEST**, which runs at maximum whatever you set.

Weather is not in that block. It has its own control in the **Weather** section of the same screen: **Weather source**, where **Inherited** leaves whatever you have set in Custom Race, **Random** lets the game roll it, and **Your picks** builds an arc from the weather you tick.

## The safety car

**Settings** → **Race setup**, in the **Auto race multipliers** block: **Safety car / Full Course Yellow**, with **On**, **Off** and **Inherited**. The default is **On**.

**On** forces the rule on for every race the app launches: a full-course yellow can be deployed after an on-track incident. Armed is not the same as guaranteed — the game still decides whether an incident deserves one, so a clean afternoon simply never sees it. **Off** forces it off everywhere. **Inherited** does not write the rule at all, so whatever your own Custom Race has is what runs, and a preset counts as your own.

So if you want the safety car available in every race, **On** is the whole answer, and you do not need to touch anything inside the game. If you never see one, read that row first: on **Inherited** the mod is not asking for it at all.

## AI aggression on AMS2 1.7.0

AMS2 1.7.0 splits AI aggression into "vs AI" and "vs player". The app writes the same value to both and checks both before the race.

## VR launches read a different display setup

Borderless is a flat-screen setting. The wizard reads and writes the display config the game uses for its desktop window, and that is the only one it touches. When you launch through **SteamVR**, through **Oculus VR**, or into AMS2's OpenXR mode via **Choose in Steam**, the game builds its window from its own VR display settings, which the app neither reads nor fixes. A green tick in the wizard is not a promise about that window.

It matters because of how a race gets built: the mod drives the game's menus in the desktop window. If that window is minimised, hidden behind something, or never drawn at all, the writes land halfway — which reaches you as **CHECK THE SETUP** with a list of groups, or a race with the wrong car or track. Keep the AMS2 desktop mirror on screen while the setup runs, and wait for **ALL SET** before you touch anything.

Shared Memory is exactly the same requirement in VR, and the warning about it appears on the panel inside the headset.

## When the mod cannot draw in the game at all

If the cover and the pill never appear — no **Setting up your race…**, no **ALL SET** — something else is hooked into the game's renderer and the in-game overlay never gets drawn.

NVIDIA's Smooth Motion is the known case: turn it off in the NVIDIA App under **Graphics** → **Automobilista 2** → **Smooth Motion**, then restart the game. Capture and streaming overlays that hook DirectX can do the same thing.

You do not have to guess which program it is. **Settings** → **Support** → **View log** names it.

## What needs AMS2 restarted

- Turning Shared Memory on.
- The borderless fix, which is written with the game closed.
- Turning Smooth Motion off.
- Changing **Most cars on track**, in **Settings** → **Performance**: *New limit saved. AMS2 reads it when it starts — if the game is open right now, restart it to race with this limit.*
- **The grids on track are out of date**, only if it appears: the app normally reloads the grids without a restart, and asks you only when that fails. **Restart AMS2 now** does it for you.

## If something looks wrong

- **"I finished the race and it never counted"** - Shared Memory. Before you pressed Start, the pill in the game would have read **SHARED MEMORY OFF**. Set it in AMS2 and restart the game.
- **"The pill says CHECK THE SETUP"** - read the bottom line of the pill: it names the groups that did not land. A preset active in Custom Race, and in VR a desktop window that is not on screen, are the two usual reasons.
- **"The mouse keeps sliding out of the game window after a few seconds"** - AMS2 is not in borderless.
- **"The wizard will not let me continue"** - **Display requirement** is not green. Close AMS2 and press **Fix it for me**; the step goes green on the spot. **Re-check** is for when you set it yourself in the game instead.
- **"The race started with a track or a rule I did not choose"** - a preset filter left on in the game, or that field set to **Inherited** in **Settings** → **Race setup**.
- **"I never get a safety car"** - check **Safety car / Full Course Yellow**. On **Inherited** the game's own value decides; **On** arms it for every race, though the game still has to judge an incident worth one.
- **"Nothing shows up inside the game: no cover, no pill"** - something is wrapping the renderer. **Settings** → **Support** → **View log** names it.
- **"I set borderless, but the game still opens fullscreen in VR"** - VR launches read their own display settings, which the wizard does not touch.
- **"Borderless costs me frames compared to fullscreen"** - borderless is required and there is no fullscreen mode. On **Automatic** the app is minimised for the whole race, so it is not drawing over the game while you drive. The lever you do have is **Settings** → **Performance** → **Most cars on track**.

## See also

- [[Installing]]
- [[Linking-With-AMS2]]
- [[Pre-Race]]
- [[Reporting-A-Bug]]
- [[Settings]]
- [[Weather-And-Race-Format]]
- [[Playing-In-VR]]
- [[VR-Troubleshooting]]
- [[Troubleshooting]]
- [[Known-Limitations]]

---

**English** · [Español](ES-Required-AMS2-Settings) · [Português](PT-Required-AMS2-Settings) · [Italiano](IT-Required-AMS2-Settings) · [Deutsch](DE-Required-AMS2-Settings) · [Français](FR-Required-AMS2-Settings) · [Русский](RU-Required-AMS2-Settings) · [한국어](KO-Required-AMS2-Settings)

_Zero to Apex 0.8.3 - page reviewed 2026-12-22._

_This wiki is regenerated from the app itself; edits made here are overwritten._
