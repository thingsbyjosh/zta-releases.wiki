# Difficulty and adaptive AI

The AI level every race goes out with: where the number comes from, what moves it on its own, and how to take it back.

## One number, between 70 and 120

Everything on this page is about a single figure: the AI strength the mod writes into your race. It runs from 70 to 120 — the rail on the calibration slider, and the one every row of **Difficulty by category** is drawn on — and the mod never writes anything outside it.

**Settings** → **Difficulty** is where you decide how that figure gets chosen. Its subtitle is *Sets the overall challenge*, and it holds six cards: **Easy**, **Medium**, **Hard**, **Extreme**, **Adaptive** and **Fixed**.

You can always check the number a race actually went out with, without trusting anything on this page. While the mod is writing your race, the panel it draws over the game lists **AI DIFFICULTY** with the figure, and the aggression value after it as `agr`. And **Settings** → **Support** → **Activity log** → **View log** opens the folder your logs live in. Every difficulty change is written down there, with the category, the number before and the number after.

## The six modes

| Card | What sets the number | Where it lands |
|---|---|---|
| **Easy** | The level of the series you enter | 70 to 80 |
| **Medium** | The level of the series you enter | 80 to 90 |
| **Hard** | The level of the series you enter | 90 to 100 |
| **Extreme** | The level of the series you enter | 100 to 120 |
| **Adaptive** | Your own pace, kept per category | 70 to 120 |
| **Fixed** | You do | 70 to 120 |

The four presets are a ramp across their own band. A level 1 series gets the bottom of the band, a level 7 series the top, and the levels in between are spread evenly. The level in question is the series', not yours: it is the **TIER N** printed on a series in **Paddock**, and the **L1** to **L7** levels on **Tree**. Nothing about the calendar year enters into it, so a preset does not get harder because a season ended. It gets harder when you race further up the ladder.

That also explains the floor people run into. **Medium** starts at 80 and never goes under it, because 80 is the bottom of its band. **Easy** is the preset that runs below 80. **Adaptive** and **Fixed** can both reach 70.

**Fixed** is the one that ignores everything else. Select it and the card grows a slider, starting at 90, and whatever you leave it on is what every race runs at: the same number in a rookie one-make series and in a works prototype, whatever your results.

One thing the cards oversell. The preset descriptions mention assists, damage and penalties — *Gentle AI, all assists, no damage*, *Max AI, no assists, full damage and strict penalties*. The mode only writes the AI number. Assists, damage and penalties stay exactly where you set them in AMS2's own options, in every mode.

## Adaptive difficulty

**Adaptive** is what a new profile is left on after the calibration race, and it is the only mode that learns.

### It is not one number, it is one per category

The big figure on the **Adaptive** card is your level: the average of the categories you have actually raced, one category one vote, plus your **Manual trim**. The card says so — *Your level: the average across your categories.*

The number a race runs at is the number of that category, plus the same trim. So the two figures are almost never identical, and that is the usual reason the app and the game disagree.

Hover the big number and **BY CATEGORY** drops down with one row per category: its number, how far it sits from your level, and how many races it rests on. **See more** opens **Difficulty by category**, the full panel, with each category drawn on the same 70 to 120 rail and a tick marking your level, so you can see at a glance which ones sit high and which sit low.

A category you have never raced has no number of its own. It borrows your level. In the **BY CATEGORY** hover its row reads *from the community · not raced yet* where the race count would be; in **Difficulty by category** it is marked **SEEDED** and its figure carries a `≈`. Race it once and it starts keeping its own.

A category you race for the first time starts from your usual number plus most of what other players needed in their first races there, measured from shared race data. TSI Cup and karting start 8 points higher, Copa Uno 1 higher, and the TC60S cars 3 or 4 lower. Your first season aims to have you running in second or third, close enough to win some races, and in your first three races in each category it adjusts faster, up to 16 points per race in either direction. From the fourth race on, and from your second season, it moves by up to 8 points per race, and an unusual race only changes the number if you accept the offer.

### What a race teaches it

Only lap time. The reference is the AI fighting for the podium in your own class, and the signal is how far your best lap sits from theirs. Where you finished, how many points you scored and how much you earned do not enter into it.

A race teaches nothing at all when any of these is true:

- You did not finish. Retiring says nothing about pace.
- You set no valid lap.
- Fewer than three rivals in your own class set a lap. In a multiclass race only your class counts.
- It was a tryout, a **Superlicense Test** or the calibration race.

- **AI difficulty** was set to **Inherited** in **Settings** → **Race setup**, so the mod does not know what the race ran at.
- You are not on **Adaptive**. Presets and **Fixed** freeze every category where it stands.

A wet race moves the number like a dry one, and the number comes down as quickly as it goes up.

The log records which one it was. A locked category is not on that list: the race still counts and your lap is still measured, only the number stays put.

One race on its own does not swing a category either. Each one decides on its recent races rather than on the last result alone, so a bad afternoon on a track you do not know gets outvoted. The exception is a clearly lost race: when you were beaten by a wide margin the correction comes straight through instead of waiting for two more weekends to confirm it.

### Manual trim

**Manual trim** sits inside the **Adaptive** card once the card is selected: minus and plus buttons around a signed number, from -10 to +10. It applies on top of every category, and it is a deliberate offset rather than a correction — the mod knows you asked for it and does not try to learn it back out.

Use it when the mode has the number right and you want to race above or below it anyway.

### Locks

**See more** → **Difficulty by category** has a padlock on every row and a **Lock all** switch at the top.

A locked category stops moving. Its races still count for everything else — money, XP, the championship, your rating — and the padlock does not freeze your **Manual trim**, which keeps applying on top. The panel says as much at the bottom: *The lock freezes what the mode learns. Your races still count, the manual trim still applies, and the category still counts toward your level.*

A seeded category cannot be locked on its own, and its padlock is greyed with the reason: it has no number of its own to freeze, since it is still following your level. **Lock all** does cover it, and with **Lock all** on, a category you try for the first time starts at your level and stays there.

## After the race

**Results** has two cards about difficulty, and they do different things.

**How did it feel** asks *How was the AI pace in this race?* on a five-step scale from **Way too easy** to **Way too hard**, with optional reasons underneath: *They ran in a tight pack*, *They were spread out, no fight*, *They drove like robots*, *Everyone pitted on the same lap*, *They never defend or overtake*, *The start and first lap*, *Their pace in the wet*, *It was my car or my day, not them*. Marking the scale is the answer; the **Send** button only confirms it is already saved.

Its effect on your own game is small on purpose. Only the two extremes count, only when you give the same one twice running in the same category, and then it moves that category by a single point. Anything in the middle changes nothing locally, and a category you have not raced yet has no number of its own to nudge, so there the answer only travels. On a preset or on **Fixed** the answer moves nothing at all, and the card tells you where it goes: *Your answer goes out with this race when you leave this screen*, or *Sharing is off, so this stays on your machine and only tunes your own game*.

**Unusual gap** is the objective one, and it only appears when the gap was too wide to be believed. It reads *You lapped X% faster than the AI fighting for the podium. Too big a gap to take at face value: it can be the track or the class, not your level*, and it offers the level it would set if it did believe the race: **Set it to 96** against **It was a one off**. It works the other way round too: when the AI was the faster one the card opens with *The AI fighting for the podium lapped X% faster than you* instead.

Read the line under it before you close the screen. When it says *If you do not answer, this race will not count toward the adaptive difficulty*, the mod applied nothing and is waiting for you: declining, ignoring it or closing the game all leave the category exactly where it was. That is deliberate, because the usual cause of a wild gap is a broken car or a ruined tyre rather than a wrong difficulty, and one crash should not cost you several clean weekends of climbing back.

The offer is never armed for a locked category.

## Aggression and mistakes

These are separate settings, and neither of them is the difficulty number.

**AI aggression**, under **Difficulty** in **Settings**, has five buttons: **Auto**, **Low**, **Medium**, **High** and **Max**. **Auto** lands on **Medium** at every level of the ladder, and that is not an oversight.

The reason is worth knowing before you reach for **High**. Every rival on your grid carries their own aggression, from their own driver profile: some defend hard, some yield. AMS2's global aggression slider does not add to those values, it overwrites them. At **Max** every driver on the grid is pinned to full aggression, at **High** they are squeezed into a narrow band near the top, and only at **Medium** and below does each rival keep the character they were given. Turn it up and you get a field of identical attackers.

So **Low** does not switch off contact. It lowers how hard the field attacks and defends overall; the rival who was written aggressive is still the most aggressive car out there. And one race ignores the setting completely: a **Superlicense Test** always runs at maximum aggression, at AI 120, with the game's AI mistakes turned off, because it is meant to be hard to win.

Mistakes are not yours to set while **AI difficulty** is on **Auto**. The mod writes AMS2's own AI mistakes setting for every race: the maximum in series up to level 4, one notch down from level 5 up. Special events are the exception: each event sets its own, and one that does not say runs the game's **x2** setting. Rivals lock up, run wide and throw positions away more often in the junior categories than in the elite, which is part of what makes the bottom of the ladder feel like the bottom of the ladder. If you would rather keep your own value, set **AI difficulty** to **Inherited** in **Settings** → **Race setup** — but that hands over the whole block, difficulty included, and the category then learns nothing.

There is one number per category, rain included. In the rain you race at your category's number, and the difference between drivers comes from each one's own wet ability; in heavy rain, TSI Cup and karting allow for how differently the AI drives there.

## What difficulty is worth

The level you race at is not free points. Every rival counts for more rating when the AI is set high, so the same win pays a bigger climb, and the reputation a points finish pays scales with the AI level too. Prize money and XP do not move with it: those follow the series, the field and where you finish.

That rating is the number in the top right corner of the app, under your name, labelled **RATING**. Reputation points are a separate figure, on the **REP** card of **Results**.

## Races that never use your number

| Race | What the AI runs at |
|---|---|
| The calibration race | The level you left on the slider on the manager screen |
| A tryout | The number a race in that series would get, from your difficulty mode and the class's own level |
| **Superlicense Test** | 120, maximum aggression, AI mistakes off |
| Anything with **AI difficulty** on **Inherited** | Whatever your own Custom Race was last set to |

None of the four teaches your categories anything. In adaptive difficulty tryouts are a little harder since 0.8.3: beating four rivals takes about the pace of fighting at the front of a full grid. With a fixed difficulty your number is respected.

## If something looks wrong

- **"The first season is far too easy, even with the AI at 120"** - check what the race actually went out at, on the setup panel the mod draws over the game: it lists **AI DIFFICULTY**. If you typed 120 into AMS2's own menus, the mod overwrote it at launch, which is what it is for. On a preset the figure comes from the series level, so a level 1 series gets the bottom of the band — 100 on **Extreme**, not 120. **Fixed** is the mode that runs exactly what you type, everywhere.
- **"Does it go up after the first season?"** - no. Nothing about the year change touches it. A preset rises as you race higher-level series, and **Adaptive** rises when you lap faster than the podium reference in a category.
- **"The rivals in my Custom AI Drivers file are down at 0.3 — is that the difficulty?"** - no. Each rival's figure there is their share of the AI level, not a level of their own: the front of the field sits near the top of the range and the tail below it, and that spread is what makes a rookie field string out and a professional one arrive nose to tail. Raising the AI level moves the whole field up; it does not change those figures.
- **"The adaptive number in the app is not the one I saw in the game"** - the big figure on the card is your level, the average across your categories, plus the trim. The race runs at the category's own number plus the same trim. Hover it, read **BY CATEGORY**, and compare the row for the category you raced.
- **"Why will it not go below 80?"** - if you are on **Medium**, 80 is the bottom of its band by design; **Easy** is the preset that runs 70 to 80. On **Adaptive** it can reach 70, but the big number is an average, so one category coming down barely moves it — read the rows instead. And check it is learning at all: a category learns nothing from a race you retired from, from one with fewer than three rivals in your class, while it is locked, or while **AI difficulty** is **Inherited**.
- **"I picked Easy when I created the profile and the AI is no different"** - that was **Career pace**, not difficulty. It scales the money, REP and XP you earn by a quarter either way, and it does not change the AI on track. You can change it in **Settings**; the AI is set by the **Difficulty** block.
- **"Aggression is on Low and they still divebomb me"** - **Low** lowers the whole field, it does not disarm the aggressive rivals, who keep their own character. Check the race was not a **Superlicense Test**, which always runs at maximum aggression whatever you have set.
- **"I set AI mistakes low in the game and it comes back changed"** - the mod writes that setting per race while **AI difficulty** is on **Auto**: the maximum up to level 4, one notch down above it. **Inherited** gives it back to you, along with the difficulty.
- **"A category shows a number I never raced to"** - look for **SEEDED** and *from the community · not raced yet* on the row. It is following your level, plus a correction if that category has one. Your first race in it replaces both.
- **"The category difficulty did not move after a race"** - open **Settings** → **Support** → **View log** and read the files in the folder it opens. A skipped race records why it was skipped, and a race that did teach something records the number before and the number after.
- **"I answered Way too easy and nothing happened"** - it takes the same extreme answer twice running in the same category. It does nothing outside **Adaptive**, nothing in a category you have not raced yet, and nothing in a locked one.
- **"I got the Unusual gap card, ignored it, and the difficulty stayed put"** - that is the designed outcome. When the card warns that the race will not count unless you answer, nothing was applied, and the only button that changes anything is **Set it to**.
- **"I locked a category and my level still changed"** - the lock freezes that category's own number. It still counts toward the average, your trim still applies over the top, and the other categories keep learning.

## See also

- [[Settings]]
- [[The-Calibration-Race]]
- [[Rivals-And-Grids]]
- [[Reading-Your-Results]]
- [[Superlicenses]]
- [[Tryouts]]
- [[Creating-Your-Driver]]
- [[Weather-And-Race-Format]]
- [[Glossary]]
- [[Troubleshooting]]

---

**English** · [Español](ES-Difficulty-And-Adaptive-AI) · [Português](PT-Difficulty-And-Adaptive-AI) · [Italiano](IT-Difficulty-And-Adaptive-AI) · [Deutsch](DE-Difficulty-And-Adaptive-AI) · [Français](FR-Difficulty-And-Adaptive-AI) · [Русский](RU-Difficulty-And-Adaptive-AI) · [한국어](KO-Difficulty-And-Adaptive-AI)

_Zero to Apex 0.8.3 - page reviewed 2026-12-22._

_This wiki is regenerated from the app itself; edits made here are overwritten._
