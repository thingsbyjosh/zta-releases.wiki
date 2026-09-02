# Liveries and skin packs

What a livery is inside your career, what changes when you install a pack of them, why a pack you already installed may not say **INSTALLED**, and how to run a paint of your own.

## A livery is a unit, not a colour

Every car in Automobilista 2 carries a fixed set of paints. In your career, a car and one of its paints together are one thing you own.

Buy a car and you buy it in the paint that was on screen when you pressed **BUY**. Move to a different paint of that same car on the pre-race screen and the main button stops offering **RACE THIS CAR**: it goes back to **BUY** and **RENT**, at that car's full price, because you are looking at a different unit. Renting works the same way — you rent one paint, for one race.

**Garage** shows each car you own in the paint you bought it in, and that is the paint it wears on track.

## Choosing one before a race

The pre-race screen has a panel headed **LIVERY**: a row of thumbnails, and on the right a counter like **3/12** — the paint you are on, out of every paint that car has. The thumbnails carry no names; hover one and it tells you the paint's number. The panel draws at most twenty-four of them even when the counter says more. The pre-race screen of a special event has the same panel.

Whichever thumbnail is highlighted when you launch is the one you go out in.

Four things take the choice away. The strip is not removed, it is dimmed: the fixed paint stays lit, the rest go grey and stop responding, and the counter turns gold with a padlock.

| Gold chip beside the round name | What the team has decided |
|---|---|
| **SET BY CONTRACT** | Car and paint. Your team supplies both. **Garage** says the same in the contract strip: **Car fixed by team**, with the car's name. |
| **Tryout — team car** | Car, paint and race length. The team lends you the equipment for the audition. |
| **ASSESSMENT: ALL FIXED** | Car, paint and length, on the calibration race. |
| No panel at all | The car has only one paint, or the team is supplying it without pinning one. |

## The pairing you settle into

With no contract you pick your own car and your own paint, and the first race you *finish* in a series settles that pairing for the season. Abandoning a race settles nothing. From then on the pre-race screen pre-selects it and shows the gold chip **Championship livery**.

That chip is the one exception to the table above. It carries a padlock like the others, but nothing is actually locked: the thumbnails stay live and you can move off them. What you get instead is a warning under the buttons before you commit, and the cost repeated inside the button itself:

> Switching colours mid-season costs −{cr}, settled after the race, and your image with sponsors takes the hit. The new car & livery become your ride.

The credits come out when the race settles, not when you press the button, and the car and paint you switched to become the ones you are held to for the rest of the season. The hit to your image is reputation points — the small number in **Market**, under **REPUTATION**. It is never itemised on screen; you simply read a lower number there afterwards.

It is not the four-digit number in the top right corner of the app. That number sits behind the label **REP**, but it is your Rating. The label is in the wrong place and it will be corrected. [[Glossary]] puts the two numbers side by side.

Between seasons this is free. Your last pairing stays pre-selected out of convenience, and moving off it costs nothing until you have finished a race with it in the new season. Under contract there is nothing to switch at all: the team decides.

## A paint is also a team

A paint is not only how a car looks. Every paint slot belongs to a team, and that team name is what you read on a seat in **Paddock** and on an offer in **Market**. The car pictured on that offer is the car that paint belongs to, so it is the car you will actually drive if you sign.

Sign for a real team and you take one of its cars in its colours, which means the driver who was in it stops racing it. In the championships that ship with a fixed line-up, every rival keeps their own paint and their own number for the whole year, so the car beside you does not change colour between rounds. [[Rivals-And-Grids]] covers what that does to the field.

## What installing a pack changes, and what it does not

A pack repaints slots that already exist. It does not add cars and it does not add paints: the counter in the **LIVERY** panel reads the same number before and after.

What you get for it is everything drawn from those slots. On track the cars wear the new paint, and the grid takes the names those paints carry, which is why drivers stop turning up in a rival team's colours. In the app the real photos replace the factory ones on the **Skins** card, in **Garage**, in the **LIVERY** picker and in **Memories**. Offers in **Market** and seat cards in **Paddock** keep drawing the factory paint; only the picture is out of date there, the car and the seat behind it are the right ones.

Those photos are built in the background from the pack's own preview images, once the app is connected to a running game, and the screens swap over on their own.

What a pack does not do: it does not rename the teams you read in **Market** and **Paddock**, does not change who lines up beside you, and does not touch your credits, your Rating or your reputation points. Drivers your career has already moved keep the seat the market gave them, paint or no paint, because that transfer is the thing you are supposed to see.

## Running a paint of your own

Yes, and there are two different questions hiding in that one.

If you mean choosing among the paints a car already has, that is the **LIVERY** panel above. Nothing to install.

If you mean a paint you made yourself, or one you downloaded outside our shortlist, the mod does not care where it came from. It reads what is in your AMS2 install's own `Vehicles\Textures\CustomLiveries\Overrides` folder, so anything sitting there counts — installed through the app, installed by hand, yours or somebody else's.

The **Skins** tab installs it for you when the archive is packed the usual way, with an `Overrides` tree inside: drop the **.zip**, **.rar** or **.7z** on the window and only the car folders are copied across. When it is not packed that way — a loose folder, a readme wrapping a second archive — the install panel says the file does not look like an AMS2 skin pack, and you copy the car folder into that same game folder yourself. Either route ends the same: restart Automobilista 2, because the game reads liveries when it starts.

Three things worth knowing if you paint your own:

- It replaces a slot. Whatever was on that number is gone until you remove your file, and your paint appears at that slot's position in the picker rather than as an extra thumbnail.
- The app can only show your paint in its thumbnails if the override declares a preview image. Without one, the picker and **Garage** keep showing the factory photo while the car on track wears yours. Nothing is broken; there is just no picture to draw.
- The name you give a paint is not decoration. When a name matches the surname of a driver on that grid, and matches only that one driver, the mod hands them that car. Name a paint after yourself and nothing happens; name one after a rival who races in that class and you have moved them into it.

## Why a pack you installed does not say INSTALLED

7-Zip is not the reason. It only unpacks the archive: if the install ran through to **Installed · restart AMS2 to see it**, unpacking worked and the files are in your game folder. The badge asks a separate, much stricter question, and it does not care how the pack got there — it reads your game's livery folder, not what you dropped on the window.

Start with the two ordinary causes. The game and the mod both read liveries at startup, so a card stays as it was until Automobilista 2 has run once with the pack in place. And a card only exists for packs on our shortlist — install something that is not on it and the paints work perfectly on track, but there is no card here to light up.

After that, the badge is looking for exact names in exact slots, and every one of these leaves it dark or short:

- **A different release of the same pack.** Authors re-release and rename as they go. The card matches the release we catalogued, byte for byte.
- **A later pack over the same car.** The second install overwrites part of the first, and the first drops to a partial count like **12/31**.
- **Two packs that share names.** The same driver, the same number, two seasons apart. Only one card is badged — the one matching more of the paints actually in your game, which is the one you installed. Installing the 2025 set is not supposed to light up the 2024 one.
- **A folder name that is not the car's.** A few packs install under a name the game resolves for itself and we do not recognise. We keep a translation list for the ones we know about; a folder that is not on it goes unread, and that one is worth reporting — it also means the grid cannot see that car's paints.
- **Spare copies of the override.** Only the file named after the car's own folder is read. Alternates and per-round variants parked beside it are ignored.

The count is the thing to read, not the badge. **19/28** is telling you exactly how far the pack got.

## When a pack takes the grid down with it

Automobilista 2 attaches each rival to a car by the name of its paint. Rename the paint the grid was pointing at and the game quietly throws away that car's whole entry and puts one of its own drivers in it. The race runs; the AI just feels wrong.

The mod checks this every race and writes what it found — including whether a pack is even the cause — into the support log, which **Settings** opens for you. The full account, and the fix, is in [[Rivals-And-Grids]].

## If something looks wrong

- **"I installed a pack and the card still says INSTALL ↗"** - nothing has read it yet. Launch Automobilista 2 once from **Hub**, then come back.
- **"The count says 6/28"** - six of that pack's paints are in place. Usually another pack for the same car went in afterwards.
- **"I have two packs for one car and only one is badged"** - the badge follows the paints your game is really using. The unbadged one is not installed, or not installed any more.
- **"The chip says Championship livery and has a padlock, but I can still click the thumbnails"** - correct. That chip names the car and paint you settled on this season; it does not lock anything. Moving off it is allowed and costs what the warning under the buttons says.
- **"The button says BUY and I already own this car"** - you own it in a different paint. Go back to the thumbnail you bought, or buy this one as its own unit.
- **"It charged me for switching to a paint I already owned"** - owning it is not the point; the season pairing is. You had already finished a race in another car or another paint. Between seasons the change is free.
- **"My own paint is on the car in the game but the app shows the old photo"** - that override declares no preview image, so there is nothing for the app to draw. It only affects pictures in the app.
- **"The paint I added is not in the picker"** - it will not be an extra thumbnail. It sits on the slot it replaced, at that slot's position.
- **"The install panel says the file isn't an AMS2 skin pack"** - there is no `Overrides` tree inside the archive. Some downloads are a readme or a manual, and some wrap a second archive; unpack it yourself and drop the inner file.
- **"The LIVERY panel is not there"** - either the car has a single paint, or the team is supplying it without pinning one.
- **"My rivals came out with generic names after I installed a pack"** - the pack renamed slots the grid was counting on. See [[Rivals-And-Grids]].
- **"Couldn't install: game install path not configured"** - the app does not know where the game lives. See [[Linking-With-AMS2]].

## See also

- [[Skins]]
- [[Pre-Race]]
- [[Garage]]
- [[Rivals-And-Grids]]
- [[Contracts]]
- [[Memories]]
- [[Glossary]]
- [[Linking-With-AMS2]]

---

**English** · [Español](ES-Skins-And-Liveries) · [Português](PT-Skins-And-Liveries) · [Italiano](IT-Skins-And-Liveries) · [Deutsch](DE-Skins-And-Liveries) · [Français](FR-Skins-And-Liveries) · [Русский](RU-Skins-And-Liveries) · [한국어](KO-Skins-And-Liveries)

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._

_This wiki is regenerated from the app itself; edits made here are overwritten._
