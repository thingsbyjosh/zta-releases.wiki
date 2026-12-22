# DLC and missing content

What the career does with the Automobilista 2 packs you do not own, and how to check what it thinks you have.

## You do not need any of it

Zero to Apex is built to run on base AMS2. On **Tree**, the categories that need paid content carry a purple **DLC** tag; the rest run on content the game already gave you. You can climb all seven levels, win championships and retire without buying a pack.

Missing content never stops the career, it reroutes it. A round on a circuit you do not have moves to another circuit. A category with no car you can use locks, and the ladder carries on around it. Special events are the one place that neither moves nor reroutes.

Two things to keep straight before anything else. The **DLC** tag on a **Tree** card is a fact about the category — *this is paid content* — and it never checks whether you own it, so it sits there either way. And a pack you own but never installed counts as missing: the career reads your install, not your receipts.

## Where the app tells you what it found

**Settings** → **Content & DLC** → **Manage**. The row in Settings reads *Packs detected in your AMS2 install. Disable one to simulate it missing.*

The popup lists every pack, one line each: the pack name, then **Track pack**, **Car pack** or **Cars & tracks**, then **Detected** or **Not detected**, then three buttons.

| Button | What it does |
|---|---|
| **Auto** | The default. The pack follows what the app finds in your install, and the line says which way that went: **on by detection** or **off by detection**. |
| **On** | You are telling the app you have it, whatever it thinks. |
| **Off** | You are telling the app to play as if you did not have it. |

The note under the title says the same: *Auto follows what the app finds in your install. On and Off are your own call and stay put through game updates.* An **On** or an **Off** is yours until you put the row back to **Auto** — a game patch or a fresh detection does not overrule it.

The app can only read your install while AMS2 is running, so a brand-new setup starts knowing nothing and says so: **Waiting for the game catalog — launch AMS2 once to detect your content.** While that line is up, every pack shows **Not detected** and nothing is locked or substituted anywhere in the career: with no evidence, the app blocks nothing. Launch AMS2 and leave it on the menus for a minute or two; if the line is still there when you come back, open the game's own Custom Race screen once, which is what makes it load its full car and track lists. Once it has seen them it remembers, and every later start of the app already knows.

Reopening **Manage** asks again. The reading is not frozen at the moment you connected, so if you opened the popup within a few seconds of starting the game and it looked wrong, **Close** it and open it again.

## Detected is not the same as owned

AMS2 puts the files for every pack on every install. Buying a pack is what unlocks it in the game's own menus, not what downloads it. So "the files are on the disk" would credit you with the entire store, and that is why the app also asks Steam which packs your account owns.

When Steam answers that a pack is not yours, the row carries an amber **Not in your Steam account** under the pack name and its content is treated as missing — even when the same row says **Detected**, because the files being there is exactly what that check is for. Buying one circuit sold on its own out of a bigger pack counts: that purchase credits its part of the pack.

The **On** button is greyed out on those rows. Hovering it explains why: *Steam says this pack is not on your account, so it cannot be turned on. Its circuits are replaced by ones you own.* Ownership is Steam's answer, not a switch in this app, so there is no button here that lets you race content you have not bought. **Auto** and **Off** still work on those rows.

That block only lands on a clear *no*. If Steam never answers — the app cannot reach it, or that pack has nothing to check against — the app asserts nothing, **Auto** goes back to following detection alone, and **On** is pressable again. That is the case that matters if you own a pack through family sharing or a second account and the app is not seeing it: no answer leaves the switch in your hands, and it stays where you put it.

## A track pack you do not have

The round moves rather than disappearing. On its card in **Race**, a small **⇄ swapped** sits next to the circuit name, and hovering it tells you the whole story: *Runs here instead of* the original circuit, *— that circuit belongs to* the pack, *which is not on your Steam account.* **Championships** lists the same stand-in on that round, so the two screens agree. You get that badge whichever way the circuit went missing, including a pack you switched **Off** yourself.

The stand-in is chosen, not random, and the same round always gets the same one. The app looks first for the same venue in a period you do have — an older or newer version of that circuit counts, and it takes the one closest to the series' own era — then any layout of that venue at all. Failing that it takes another circuit of the same kind: a road course is replaced by a road course, an oval by an oval, a kart track by a kart track, and it prefers one of similar standing on the same continent before it worries about matching the era or the country. The monster layouts, the Nordschleife and the full Gesamtstrecke, are never used as a stand-in for somebody else's round; they are raced when the calendar genuinely calls for them.

A stand-in is not repeated within a season either. The app works through the championship's rounds in order and skips the circuits the championship already visits and the ones it has already handed to an earlier round, for as long as another suitable circuit is left. Only when every circuit of the right kind is taken does a venue come round twice, which can happen in the categories with few circuits to choose from, such as rallycross.

Only the venue changes. The date, the format, the race length, the grid size, the points and the prize are the round the championship authored. When a weekend runs several classes together, the whole weekend moves to one stand-in, so a multiclass meeting is never split across two circuits.

When nothing suitable is installed, the round locks instead. Its status chip reads **Locked**, the card carries **Requires DLC** followed by the pack name, and it cannot be entered. The **Locked** filter at the top of **Race** gathers all of them. That lock lives on **Race**: **Championships** is an informative view and keeps printing the round's original circuit name.

## A car pack you do not have

Cars are not substituted. If a category ends up with no car you can use, the whole series locks — every round of it, all season, marked **Locked** and **Requires DLC** with the pack it needs. This check runs before the circuit one, so a series locked for its cars stays locked wherever it was going to race.

That lock reaches further than the calendar. **Paddock** stops offering seats in that series, because an offer you could not race is a trap, and an academy promotion never routes you into it either. Rivals from the pack disappear too: a grid is built only from the models you can use, so a car you are missing never lines up next to you.

When a category still has some of its cars, nothing locks. The grid simply uses the ones you have.

Two nuances are worth knowing. Turning a pack **Off** removes exactly the cars that pack sells, so switching off a pack that adds a single car to an otherwise base category takes that one car out and leaves the category alone. And where several packs feed the same category — the top classes are like this — a Steam *not yours* answer does not pull cars out of it, because it cannot tell which pack a shared category's cars came from and would take down cars you do own.

## Special events

An event is its circuit and its car, so nothing about it gets swapped. The check happens before you enter rather than while the race is being set up.

On the card in the events grid, where a live event would say **ENTER**, a blocked one says **NEEDS** and the pack name instead, and the card does not open. When the app knows something is missing but cannot name the product, it says **MISSING CONTENT**. The same block appears on the event teaser on **Hub**.

If you reach the event's pre-race screen, it is spelled out in full: **You need {pack}**, with *This event runs on content you don't own yet: {pack}. Once you have it, the event opens up on its own.* The unnamed version reads **Missing content** — *This event runs on content you don't have installed.*

A multiclass event is only blocked when you have no car for any of its classes. If you have a car for one of them, you enter and race it; the class you are missing is left out of the grid.

## Trying a pack before you buy it

That is what **Off** is for. Set a pack to **Off** and the career plays exactly as it would for someone who does not own it: its circuits get replaced, its series lock, its cars vanish from the grids. Run a season like that to see how much of a calendar you would actually be missing, then put the row back to **Auto** and everything returns.

Your choices live with the app, not with your career, so they survive a game update and they read the same from every profile.

## When a car disappears from your Garage

Before AMS2 has run once, the app filters nothing, so **Garage** and the car lists show the full catalogue. The first time the app reads your install, anything it decides you cannot use drops out of every list it appeared in, **Garage** included. The line under the title, **{n} owned · {m} classes**, drops with it, and a garage left with nothing shows **You need a car in this class**.

Three things cause it, and **Settings** → **Content & DLC** tells you which:

- The car's pack says **Not detected**. AMS2 is no longer listing that car, which usually means verifying or reinstalling the game files.
- The row says **Not in your Steam account**. The files are there but your account does not own the pack.
- You set that pack to **Off** yourself.

The car is not sold, not lost and not refunded. Ownership lives in your career save, untouched. Install the pack, buy it, or set the row back to **On** where that is allowed, and the car is on the shelf again with the same livery you gave it. Nothing else in the save moves either way.

## If something looks wrong

- **"A round is being run at a circuit that is not on the championship's calendar"** - you do not have the original. Hover the **⇄ swapped** badge next to the circuit name to see which circuit it replaces and which pack it wanted.
- **"Every single round of a series says Requires DLC"** - that is the car lock, not the track one: the category has no car you can use. The pack name is on the badge.
- **"A pack I own says Not detected"** - the app has not read your install yet, or AMS2 is not listing it. Launch AMS2, let it reach the menus, open its Custom Race screen once and come back. If it still says **Not detected**, set the row to **On**.
- **"A row says Detected and Not in your Steam account at the same time"** - the files are installed, the purchase is not on your account. AMS2 ships every pack's files to everyone, so that pair is the normal look of a pack you have not bought.
- **"The On button will not press"** - Steam answered that the pack is not on your account, and no switch here overrides that. Buy the pack, or use **Off** and **Auto**, which still work on that row.
- **"A pack is set to On and its content is gone anyway"** - the same thing: the row picked up a Steam *not yours* after you set it. Press **Auto** to tidy the row up.
- **"I bought the pack and the round is still locked"** - the app reads your install and asks Steam while AMS2 runs. Start the game once so it picks up the new content, then open **Manage** again and check the row says **Detected** with no amber line.
- **"A car is gone from my Garage"** - see the section above. It is still in your save and it comes back with its pack.
- **"Tree shows a DLC tag on a category I own"** - that tag means the category is paid content and never checks your install. **Settings** → **Content & DLC** is the screen that knows what you have.
- **"A special event will not let me in, but a normal round on that circuit works"** - normal rounds get a stand-in circuit; events do not. An event is its own circuit and its own car.
- **"Nothing was locked when I started and now rounds are locking"** - the app had not seen your install on that first run, so it blocked nothing. What you are seeing now is the real state.
- **"Championships still shows the original circuit for a round Race says is Locked"** - that view prints the authored calendar. The lock, and the entry, live on **Race**.
- **"I turned a pack Off and want everything back"** - set the row to **Auto**. Detection takes over again and the substitutions and locks it caused disappear.

## See also

- [[Tree]]
- [[Race]]
- [[Championships]]
- [[Garage]]
- [[Settings]]
- [[Special-Events]]
- [[Fictional-Tracks]]
- [[Series-And-Eras]]
- [[Rivals-And-Grids]]
- [[The-Driver-Market]]
- [[Troubleshooting]]

---

**English** · [Español](ES-DLC-And-Missing-Content) · [Português](PT-DLC-And-Missing-Content) · [Italiano](IT-DLC-And-Missing-Content) · [Deutsch](DE-DLC-And-Missing-Content) · [Français](FR-DLC-And-Missing-Content) · [Русский](RU-DLC-And-Missing-Content) · [한국어](KO-DLC-And-Missing-Content)

_Zero to Apex 0.8.3 - page reviewed 2026-12-22._

_This wiki is regenerated from the app itself; edits made here are overwritten._
