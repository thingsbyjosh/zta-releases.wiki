# Navigating without a mouse

Every screen in the app can be driven with the arrow keys, with a controller or a wheel, or with the pointer in your headset. Nothing in it is mouse-only.

## The keyboard is always on

The arrow keys move the focus to the nearest thing in the direction you press, keeping the row or the column instead of drifting off diagonally. A box marks where you are. It disappears the moment you touch the mouse, because with a pointer on screen you do not need it, and it comes back on the next key press.

**Enter** activates what the box is on. **Escape** closes whatever is open.

Moving the focus scrolls for you. When the next entry in a list is below the fold, the app brings it into view, so a long calendar is walked with the down arrow rather than with the scrollbar.

**Q** and **E** step through the tabs in the top bar, wrapping round at the ends. The arrows never jump between tabs, and that is deliberate: arrows stay inside the content of the screen you are on, so there is never a doubt about whether you are pointing at a tab or at what the tab is showing. One label up there is worth reading carefully while you are passing through it: **REP** followed by a four-digit number, under your name, is your Rating, not your reputation points. The label is in the wrong place and it will be corrected. Your reputation points are the shorter number in **Market**, under **REPUTATION**.

Inside a text field the arrows move the text cursor, as they should. The focus stops travelling until you leave the field.

**Ctrl +** and **Ctrl -** change the interface size, **Ctrl 0** puts it back to 100%.

None of this depends on the controller switch in **Settings**. The keyboard works whether that is **On** or **Off**.

## A controller or a wheel

Turn it on in **Settings** → **Controller / wheel** → **Controller control** → **On**. The defaults are what the subtitle promises: *Navigate the app with the D-pad or stick; A to select, B to go back, LB/RB switch tabs.* The left stick moves the focus as well as the D-pad, and holding a direction repeats it.

**Select / confirm** clicks whatever the box is on. On a text field it does not click anything: the field is simply where you are, and what you type goes into it.

**Back** clicks the screen's own back button when it has one, and behaves like **Escape** when it does not, which closes a sheet or a dialog.

Everything you have plugged in works at once. A wheel, a button box and a pad all navigate at the same time, each with its own bindings, so there is no active device to choose and nothing to switch between. A device that has been rebound is tagged **custom** in **Detected devices**, and **Reset to defaults** only touches the one selected in that list.

That list is also the diagnostic. Each row shows on the right what you are pressing on that device right now — **Button 3**, or **Axis 9 (-0.71)**. Press a button and watch it: if nothing appears there, the app is not receiving that device at all and rebinding will not help. A wheel's D-pad usually arrives as an axis rather than as buttons, which is why the label sometimes reads **Axis**; it is accepted as a binding exactly like a button.

An empty list does not mean the device is broken, and the app says so: *No device detected yet. Press a button on your controller or wheel with this window in front: the browser does not reveal a device until you do.*

## Long screens and dropdowns

Two arrows sit against the right edge of the app. They appear only when there is something to scroll, they go dim at each end, and each press moves a bit less than a screenful so you keep your bearings. They are there for a pointer — a headset laser, or a mouse — and they are not stops for the focus: with a keyboard or a pad you scroll by moving the focus, which is quicker.

Dropdowns are drawn inside the window as a list of ordinary buttons with big rows, so the focus walks them like anything else and a laser can hit them. One opens already scrolled to the value you have, which matters on the long ones, such as the year of birth when you create your driver.

## Pointing inside the headset

The panel is aimed two ways and you do not pick between them. Move a controller and its laser takes over. Leave the controllers alone for a second or two — which is what happens with both hands on a wheel — and aiming passes to where you are looking, marked by a ring on the panel.

**The click is a key. It is never the trigger alone, and it is never staring at something long enough.** The key is **VR confirm key**, in the block under **Play**, and it starts as **M**. That one key clicks in both aiming modes, which is why there is only one gesture to learn.

So when the marker follows you around the panel and confirming does nothing, work down this list:

- **Watch the marker itself.** It changes the instant the key registers: the ring fills in. If it never changes, the key is not reaching the app and the problem is which key. If it does change and nothing happens, the click went out and there was nothing clickable under it.
- **Check which key it is.** **VR confirm key** shows the current one. If you have just changed it, it applies the next time you launch the game rather than straight away, and the line under it says so.
- **You do not need to click the app first.** The key is read while Automobilista 2 holds the focus — that is the whole point of it being a key. It is also why one the game uses fires both things at once, and why the app warns you when you pick one: **{key} also confirms in AMS2. Pressing it will probably do something besides the click.**
- **The trigger by itself does not click the SteamVR panel.** The game owns the trigger there. Use the key.
- **On track, nothing clicks.** The panel is away while you drive and nothing brings it back, which is a rule rather than a fault.

The stick on a controller scrolls whichever list you are pointing at.

## Typing without touching a keyboard

Click a text field with the headset pointer and a keyboard opens along the bottom of the app: letters, digits, **⇧** for a single capital, **⌫**, and **space**, **clear** and **done**. The field being typed into is outlined in colour, because with the app in the background there is no blinking cursor to tell you where the letters are going. There is no Ñ and there are no accents, on purpose — fewer keys is fewer places to miss with your eyes. Use it for your driver name, a team name, a profile name or the livery search box.

It is armed for **SteamVR** and **Oculus VR** launches only, not for **Choose in Steam**.

On the desktop there is no on-screen keyboard and there does not need to be: a real keyboard types into whichever field the focus is on.

## Moving between the app and the game

This is the swap most people reach for Alt+Tab to do, and the app does it for you.

**Auto-switch focus**, in **Settings** → **App preferences**, is the setting. On **Automatic**, which is how it ships, the two trade places at four moments: when Automobilista 2 finishes loading and reaches its own main menu after **Play**, the app comes to the front; when you launch a race, the app minimises itself and leaves you looking at the game; when you abandon a race back to the menu, it returns; and when your race has been scored, it comes back with **Results** open.

That last one is worth reading twice. Crossing the finish line is not leaving the race. The app waits until the game is back on its own main menu before it comes forward, because landing on top of a session you still have to quit out of would help nobody. Quit out and it appears.

It comes back in the window state you last chose. The buttons at the top right — **Minimize**, **Windowed mode**, **Fullscreen**, **Close** — set a preference rather than a one-off: leave the app in a window and it returns as a window, in the same place and at the same size, race after race.

When the swap does not happen, it is one of these, and every one of them is visible somewhere on screen:

- **Auto-switch focus** is on **Manual**: *Turn off to manage the window yourself with the controls at the top right.* Then the windows are yours, by design.
- You are in VR with **VR overlay panel** on. The app deliberately does not pull focus there: taking it away from the game in VR can stall its loading, and the panel is in front of you anyway. Use the panel, or turn the panel off and a VR launch behaves exactly like a flat one.
- Automobilista 2 is not running borderless. In management mode the app covers the game window, and a window the game owns exclusively cannot be covered — focus flicks between the two instead of settling. The first-run wizard checks this and says **Borderless is enabled** or **AMS2 is not in borderless mode**, with **Fix it for me**.
- **Race simulation (debug)** is on. There is nothing to drive, so the app stays where it is and the wait screen reads **Simulating race…**.
- The amber **Shared Memory disabled in AMS2** banner is up. The app cannot see what the game is doing, so it cannot tell when you are back at the menu — and the race is not being scored either way. Fix that first: *Enable it in AMS2: Options → System → Shared Memory = "Project CARS 2", then restart the game.*

There is one moment when you should not swap by hand at all. While the hands-off reminder is up, the mod is walking through the game's own menus and writing your race into them, and the game cannot tell your input from the mod's: *Don't Alt+Tab by hand either. The app steps aside on its own and comes back when the race is over.* Wait for **ALL SET**.

## If something looks wrong

- **"The auto-switch does nothing and I have to Alt+Tab every time"** - work through the five causes above in order: **Auto-switch focus** on **Automatic**, borderless in AMS2, and, in VR, whether **VR overlay panel** is on, which suppresses the switching on purpose.
- **"It comes back on top of everything and I want a window"** - press the window button at the top right once. That choice is remembered, and the auto-switch respects it from then on.
- **"The app takes ages to come back after a race"** - it is waiting for the game's main menu. Exit the session in Automobilista 2 and it appears.
- **"My wheel is not in Detected devices"** - press a button on it with the app window in front. Nothing is listed until you do, and that is the browser engine underneath, not the mod.
- **"The focus moves but Select does nothing"** - if the box is on a text field, that is correct: it is a place to type, not a button. Anywhere else, check what **Select / confirm** is bound to for that device.
- **"The focus drifts on its own without me touching anything"** - an axis is resting where a binding expects it. Each axis's first reading is taken as its resting position, so a pedal held down when the app opened stays miscalibrated until you unplug and replug the device. **Reset to defaults** for that device, then rebind.
- **"The arrows will not move onto the tabs"** - deliberate. Use **Q** and **E**, or the bumpers.
- **"I see the gaze dot but confirming does nothing"** - the click is the **VR confirm key**, which starts as **M**, and the ring fills in when it registers. If you changed the key it only applies from the next launch. The trigger alone does not click the SteamVR panel.
- **"The marker does not follow my eyes"** - a controller is awake and has the aim while it is being tracked. Leave it still and out of sight for a second or two and aiming returns to your gaze.
- **"The dot vanishes when I look away from the panel"** - it hides about a second after your gaze leaves it and comes straight back when you look at the panel again.
- **"Clicks land next to what I am pointing at"** - the panel picture has gone stale rather than the pointer misbehaving. Close and relaunch from **Play**.

## See also

- [[Playing-In-VR]]
- [[VR-Troubleshooting]]
- [[Settings]]
- [[Required-AMS2-Settings]]
- [[Linking-With-AMS2]]
- [[Reading-Your-Results]]
- [[Troubleshooting]]

---

**English** · [Español](ES-Navigating-Without-A-Mouse) · [Português](PT-Navigating-Without-A-Mouse) · [Italiano](IT-Navigating-Without-A-Mouse) · [Deutsch](DE-Navigating-Without-A-Mouse) · [Français](FR-Navigating-Without-A-Mouse) · [Русский](RU-Navigating-Without-A-Mouse) · [한국어](KO-Navigating-Without-A-Mouse)

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._

_This wiki is regenerated from the app itself; edits made here are overwritten._
