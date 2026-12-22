# Weather and Race Format

Every race you launch gets written into Automobilista 2 for you: its length, its weather, its pit rules, its sessions and its time of day. This page is what gets written, and which of it is yours to change.

## Where the controls live

**Settings**, then the **Race setup** row, then **Open**. You can also change tyre wear, fuel use and weather from the pre-race screen, with the three buttons beside the race length. The weather you pick there is the one the race uses; in a special event it can only be changed when the event does not set it. Three blocks live in Settings:

| Block | What it decides |
|---|---|
| **Auto or Inherited** | Whether the career writes a field or leaves your own Custom Race setup alone |
| **Auto race multipliers** | Tyre wear and fuel use scaled to how long the race actually is. The **Safety car / Full Course Yellow** switch sits on the last row of this block |
| **Weather** | Where the weather comes from, and which kinds can show up |

The line under the first block draws that block's boundary: *Applies to calendar races. The calibration race, contract trials and special events always use their own setup.* Those three carry their own format because in them the format is the point — see [[The-Calibration-Race]], [[Tryouts]] and [[Special-Events]]. The weather block is bounded by its own line, a little further down. The multipliers and the safety car are not bounded at all: they apply to every race the mod launches for you.

## Auto or Inherited

Six fields, two buttons each. **Auto** means the career writes the value. **Inherited** means it writes nothing, so whatever that field was last set to in Custom Race is what runs.

| Field | What **Auto** writes |
|---|---|
| **Start time** | The hour the round really starts |
| **Time progression** | Clock acceleration matched to the length you picked |
| **Start type** | **Standing** or **Rolling**, per the real series |
| **Pit rules** | Mandatory stop, refuelling, minimum tyres, pit lane limit |
| **AI difficulty** | Skill, aggression and mistakes from your **Difficulty** settings |
| **Practice & qualifying** | Session lengths, and qualifying on every race |

Two things the row does not cover. A **Superlicense Test** runs at maximum AI whatever you set here. Practice and qualifying also run in real time when the race uses accelerated time, so they never inherit an earlier race's multiplier. And weather is deliberately absent: it used to have a row here *and* its own mode below, and the row won in silence, so choosing a weather mode did nothing. The mode is the only weather control now.

## Race length

**Pre-Race** has a **RACE LENGTH** row with six buttons: 5%, 10%, 25%, 50%, 75%, 100%. Under them, in large type, is the length you will actually drive — laps, or minutes and hours — with the percentage small underneath. Read the big number, not the percentage: it is the one that tells you a six-hour round at 25% is still an hour and a half.

A percentage that would put the race under three laps or eight minutes is greyed out and says why on hover: *< 3 laps*, *< 8 min*. 100% is never greyed out. The app remembers your last choice and offers it again on the next race, dropping to the shortest available length if your usual one is below the minimum here.

Shortening costs you nothing on a calendar round. The prize on the card is the round's prize whatever length you drive; the percentage is a comfort setting that compresses your real playing time. Special events are the exception, and they say so under the buttons: **Shorter duration → proportionally smaller reward**. On an event the readout beside **RACE LENGTH** spells the split out too — the length you will drive, then **reward** and the same percentage.

With **Time progression** on **Auto**, the in-race clock speeds up as you shorten, so a race that should end in the dark still ends in the dark.

### When the selector is locked

The greyed-out selector always comes with a gold lock chip in the **Pre-Race** header. Three of them freeze the length:

- **ASSESSMENT: ALL FIXED** — the calibration race. Car, livery and distance are all fixed so the measurement means something.
- **TRYOUT: TEAM CAR** — a free tryout, run in the team's car over the trial's own distance.
- An accepted substitution from your **Inbox**: the team hands you its car for one round, at that round's distance.

A works contract is **not** one of them, and neither is a special event. **SET BY CONTRACT** fixes your car and your livery. **CHAMPIONSHIP LIVERY** fixes nothing — it marks the car and colours you have already raced in that series this season, and you can still pick another; it just costs you, and the button says how much. Neither chip touches the length. If you remember signing in a series and losing the selector the following season, that was a bug and it is fixed — the distance selector is yours in every seat.

### Sprint, Feature, Endurance

Each calendar card names its format next to the circuit: **Sprint**, **Feature** or **Endurance**. It is not decoration, it edits the rules. An endurance round gets a mandatory stop and refuelling even where the category's own regulations banned refuelling, because a six-hour race without a stop is not a race. A sprint round drops the mandatory stop even in a category that normally has one. A feature round runs the category's rules untouched. Some cards also carry **(1/2 points)**, which is the format's other consequence — see [[Championships]].

## Tyre wear and fuel

**Auto race multipliers** has two switches, **Tyre wear** and **Fuel usage**, each **On** or **Inherited**. With one **On**, the mod raises that setting on shorter races so strategy still matters, and puts your own game setting back when the race is over.

The scale is tied to the race's own full distance, not to a fixed yardstick: full and three-quarter distance run authentic, half distance doubles, a quarter quadruples, and both multipliers stop at x5, the highest step Automobilista 2's own menus offer. Because the scale is anchored to the race you are running, what you burn can never come out above one tank. Very short races are the honest trade-off: at 5% or 10% the multiplier no longer fully compensates for the full distance, but everything written is a value the game can actually do.

The grey line under the **RACE LENGTH** buttons previews both axes for the length you have selected, before you launch, so you can plan a setup and a stop. It reads `x2`, `x4` and so on where it scales, **Inherited** where you set that row to **Inherited**, and **Your setting** at lengths that need no scaling — that last label is a leftover from older behaviour, and what runs there is the game's authentic wear. At 5% and 10% the tyre figure on that line overshoots and reads `x7`; the race is run at x5.

The **Your setting** label is the one that catches people out. With a switch **On**, the distance scale is the whole truth: your own Automobilista 2 gameplay setting only rules while the row is on **Inherited**. If you had tyre wear turned off in the game and ran full-length races on green tyres, setting the row to **Inherited** is what you want; leaving it on will give you authentic wear.

## Weather

**Weather** has one control, **Weather source**, with three positions.

| **Weather source** | What happens |
|---|---|
| **Random** | The game rolls each weather slot itself, independently. The default. |
| **Inherited** | Nothing is written. Your Custom Race weather is what runs. |
| **Your picks** | The mod builds the session's weather, using only the kinds you tick. |

**Your picks** opens a grid of fourteen tiles using Automobilista 2's own weather photos, so you recognise each by its picture: **Clear**, **Partly cloudy**, **Medium cloud**, **Mostly cloudy**, **Overcast**, **Drizzle**, **Rain**, **Storm**, **Thunderstorm**, **Mist**, **Hazy**, **Misty with rain**, **Dense fog**, **Dense fog with rain**. A ticked tile shows its photo lit with a filled square; an unticked one goes dark and hollow. You cannot untick every single one.

Only **Your picks** gives you an arc. The mod draws a shape for the session first — it worsens, it clears, it holds steady, or it peaks and eases — and then walks along it in small steps, so the session moves the way real weather moves instead of flipping between sun and thunderstorm. Fog is treated as its own family rather than a heavier cloud, so a foggy session stays foggy and can thicken into rain, and once in a while a front arrives out of nowhere. Steady is by far the most common shape, and rain shows up without being the norm.

Ticking a narrower selection narrows the steps, not just the pool: with only two kinds ticked, those two are next-door neighbours and the session moves between them. The arc belongs to the round and the season, not to the moment you launch: the same round always draws the same shape in the same year, and a different one next year.

How many changes fit depends on the session. A short qualifying gets one or two, an hour-long race up to three, anything past two hours always gets four — and practice, qualifying and the race each get their own count.

### What overrides your choice

One round on the whole calendar has its weather written in by hand, and it beats all three modes: the Group C round at Silverstone in May runs a **Thunderstorm**. Special events likewise keep the weather their author gave them, and show it on the event card and in the event's **Weather** line before you enter.

### Rain and the AI

Rain does not slow the field through a general handicap: the game's Wet AI Skill stays at 100%, and the difference between drivers in the wet comes from each one's own wet ability. There is one difficulty number per category, rain included; in heavy rain, TSI Cup and karting allow for how differently the AI drives there. [[Difficulty-And-Adaptive-AI]] covers the difficulty number itself.

## The safety car

**Safety car / Full Course Yellow** has three positions, and the default for a new career is **On**.

- **On** forces the rule on for every race: a full-course yellow can be deployed after an on-track incident.
- **Off** forces it off.
- **Inherited** never touches it, so whatever your own Custom Race has set is what runs.

If safety cars are appearing in races you did not expect them in, that is **On** doing its job across the whole calendar rather than a per-round rule. Move it to **Off** to be rid of them, or to **Inherited** to decide it yourself in the game. Scheduled full-course yellows — the kind the game can drop on a timer regardless of incidents — are always off.

The switch used to have two positions, and its "No" behaved more like "leave it alone" than an actual no. If you had made your peace with the old one, your choice carried over as the explicit **On** or **Off** you had.

## Pit rules and starts

Every championship carries its own rules and the mod writes them for each race: standing or rolling start, mandatory stop or not, how many tyres you must change at that stop, whether refuelling is allowed, and the pit lane speed limit. They follow the real regulations of the era, so there is no mandatory stop in period Formula One, a GT window forces you to stop but not to change rubber, and pit lane limits run anywhere from 40 to 100 km/h depending on the championship — with a circuit's own limit winning where it has one, which is why a street round can run 60 while the same cars run 80 everywhere else.

Refuelling is the one to watch. It is only banned where it was really banned — Formula One from 1984 to 1993 and from 2010 on — and a ban binds the AI too. In a long race under a ban you can genuinely see a rival stranded out of fuel, which is the rule working, not a fault. Everywhere else refuelling is allowed, which costs nothing in realism since nobody pits when no stop is required.

Qualifying runs before every race. Its length follows the category: ten minutes for karts and club cars, fifteen for touring cars and one-make cups, twenty for GT and single-seaters, twenty-five for stock cars, and thirty — a superpole-length session — for prototypes and endurance. Practice gets a length from the round, but the mod never switches practice on — it runs only if you have it enabled in your own weekend setup, which is why the summary can say a length **if enabled**.

## What you can read before the green light

When the race has been written, the mod puts an **ALL SET** panel on the game's screen: *Your race is configured. Some of it will not show here until the race loads, so do not worry if something looks wrong: leave it and hit Start.* Take it literally, and do not touch the settings it prepared.

Beside it, the loading cover lists what was written, row by row: **RACE**, **RIVALS**, **AI DIFFICULTY**, **WEATHER**, **START TIME**, **START**, **PIT RULES**, **PRACTICE / QUALI**. **WEATHER** spells the sequence out in words with arrows between the states, so this is where you find out what is coming — the app's **Pre-Race** screen does not tell you. A field you set to **Inherited** reads **Your setup** instead of a value.

If something could not be applied, the panel turns into **CHECK THE SETUP** — *We could not apply everything. Check this before hitting Start:* — and names the groups that failed. Most reuse the cover's labels; **CAR** and **TRACK** appear only here, because the car and the circuit are checked after they land rather than listed up front. That is your cue to back out and relaunch rather than start the race.

## If something looks wrong

- **"Mist and Haze looked swapped"** — that was a bug (name and picture were the wrong way round) and it is fixed in 0.8.3.
- **"I ticked only dry weather and it rained"** — check the source is on **Your picks** and not **Random** or **Inherited**, and check the round: the Group C round at Silverstone is authored as a **Thunderstorm** and overrides every mode, as does a special event's own weather.
- **"The weather still jumps from sun to storm and back"** — you are on **Random**, which is the default and hands each slot to the game separately. **Your picks** is the mode that builds an arc.
- **"I picked two weather types and the session never changed"** — that was a real bug and it is fixed. The session now steps between the types you ticked instead of walking the full scale and getting stranded on the far side of a gap.
- **"I can't change the race distance any more"** — look for the gold lock chip in the **Pre-Race** header. **ASSESSMENT: ALL FIXED**, **TRYOUT: TEAM CAR** and an accepted substitution fix the length; **SET BY CONTRACT** and **CHAMPIONSHIP LIVERY** do not. If a works seat is greying out the selector, you are on a build from before that was fixed.
- **"Some percentages are greyed out"** — they would produce a race under three laps or eight minutes. Hover one and it tells you which.
- **"Every race is longer than the fuel tank"** — that was a real bug: the multiplier measured against a fixed yardstick instead of the race you were running, so a fourteen-lap race asked for twenty-one laps of fuel. It is now tied to your distance choice, and what you burn can never exceed one tank. If you still cannot make the distance, read the grey line under **RACE LENGTH** before launching, or set **Fuel usage** to **Inherited**.
- **"The AI ran out of fuel"** — in Formula One from 1984 to 1993 and from 2010 on, refuelling is banned for everyone, the AI included. That is the real regulation. Elsewhere, check the same wear line.
- **"My tyres never wear"** — with **Tyre wear** **On** the distance scale rules and a full-length race runs authentic wear. If tyres stay green all race, the row is on **Inherited** and your own Automobilista 2 tyre wear setting is what is running.
- **"The wear line says x7 but the game shows x5"** — the tyre preview overshoots at 5% and 10%. **x5** is the top of the game's own scale, and x5 is what the race runs.
- **"The wear note says Your setting but the game shows Authentic"** — the note's wording is a leftover; at lengths that need no scaling the mod writes authentic wear. Set the row to **Inherited** if you want your own setting back.
- **"There is a safety car in every race"** — **Safety car / Full Course Yellow** defaults to **On** and forces the rule on for the whole calendar. **Off** removes it, **Inherited** hands the decision back to your Custom Race.
- **"Practice never appears"** — the mod sets practice's length but never switches it on. Enable practice in your own weekend setup. The cover says **if enabled** for exactly this reason.
- **"The race was three times longer than I expected"** — the big number under **RACE LENGTH** is the length you will drive; the series' full length is not shown any more. Anything over an hour reads as hours and minutes.
- **"CHECK THE SETUP named WEATHER"** — one or more weather values did not land in the game's session. Back out of the race and launch it again rather than starting it.
- **"The loading panel never goes away"** — that is a Shared Memory problem, not a format one. The panel says **SHARED MEMORY OFF** in that case, and [[Linking-With-AMS2]] has the fix.

## See also

- [[Pre-Race]]
- [[Settings]]
- [[Race]]
- [[Difficulty-And-Adaptive-AI]]
- [[Special-Events]]
- [[Series-And-Eras]]
- [[Championships]]
- [[The-Calibration-Race]]
- [[Tryouts]]
- [[Your-First-Race-Start-To-Finish]]
- [[Linking-With-AMS2]]
- [[Glossary]]

---

**English** · [Español](ES-Weather-And-Race-Format) · [Português](PT-Weather-And-Race-Format) · [Italiano](IT-Weather-And-Race-Format) · [Deutsch](DE-Weather-And-Race-Format) · [Français](FR-Weather-And-Race-Format) · [Русский](RU-Weather-And-Race-Format) · [한국어](KO-Weather-And-Race-Format)

_Zero to Apex 0.8.3 - page reviewed 2026-12-22._

_This wiki is regenerated from the app itself; edits made here are overwritten._
