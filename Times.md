# Race Times

The log of every race you have run, and behind each line, the full grid with its lap times.

## The log

The **Times** tab opens on **Race Times**, one row per race, newest at the top. The line under the title tells you what you can do with it: **Your best lap and race time per race** when the rows are just a record, **Open a race for the full grid** once at least one of them can be opened.

| Column | What it shows |
|---|---|
| **DATE** | The career date you raced on: day and month, then the year. |
| **TRACK** | The circuit and its layout, as Automobilista 2 names them. |
| **CLASS** | The class you drove, with a coloured dot for its discipline. |
| **RESULT** | **P{position} / {field}**, gold for a win and cyan for a podium, or **DNF**. |
| **BEST LAP** | Your own fastest lap of that race, to the thousandth. |
| **RACE TIME** | Your total, which is the sum of your laps. |

The purple in **BEST LAP** is the colour of that column, not a claim that the lap was the fastest of the race. Purple only means "fastest lap" inside an opened grid.

A race lands here when the app scores it, so what you see in this list is the same result you saw on **Results**. Quitting a race before your own race ends writes nothing at all, so it never reaches the log. Retiring to the garage is not that: it is scored, and it lands here as **DNF**.

The log runs across seasons and across series: the year in **DATE** is what separates 2026 from 2027, and there is no filter. It keeps the last 80 races and drops the oldest when a new race pushes it over, so a first season eventually falls off the bottom. It lives in your save, so each driver profile has its own.

With nothing logged yet the screen says **No races yet. Run a race to log your times.**

## Opening a race

A row you can open carries a **›** on the right, and the pointer turns into a hand over it. Click it, or move onto it and press Enter. Rows without the arrow have no grid stored: the race ran before the app kept per-driver rows, or the app could not read the field when it scored that race. Either way they stay as a single line for good.

The detail opens with the class, the circuit, the date, your result and your race time across the top, and **← BACK** on the right. Underneath is the whole field.

| Column | What it shows |
|---|---|
| **POS** | The finishing position, or **DNF** for a car that did not classify. |
| **DRIVER** | The driver's name. Your own row is the tinted one. |
| **CLASS** | The class that car ran in, with its discipline dot. The same for every row in a single-class race. |
| **LAPS** | Laps completed. |
| **BEST LAP** | That driver's fastest lap. The single fastest of the race is printed in purple. |
| **RACE TIME** | The sum of that driver's laps. |
| **GAP** | The distance to the winner. |

Rows sit in the order the game classified them, retirements included, so a car that stopped on lap three stays where the game put it rather than being pushed to the bottom.

Two things about **RACE TIME** in this table. It is a sum of laps, not a stopwatch, which is why a car that ran fewer laps can show a smaller number than the winner: compare rows with **GAP**, never with **RACE TIME**. And a dash there means the app has no total for that car, because it never counted a completed lap from it. A retirement on the opening lap looks like this, and so does an older race logged before the app kept totals for the AI.

Your own row carries the name on your driver card now. Rename your driver and every old race in the log renames with you, because the log is your record rather than a transcript.

## The GAP column, and the rows that say —

**GAP** reads three ways: a time for a car on the winner's lap, **+N L** for a car N laps down, and **—** when there is no reliable figure. The winner's own row is a dash, and so is every retirement. The footer repeats the rule: *Race time = sum of laps · gap to the winner (laps down shown as +N L)*.

The dash on the other rows needs the story behind it. Your race is scored the moment two things are true at once: you are out of the car, and the winner has crossed the line. That is normally the moment you cross the line yourself, with part of the field still running its final lap. Those cars are recorded one lap short of where they are going to end up.

Count laps naively at that instant and everyone behind you looks a lap down, which is nonsense. So the app also records whether each row was a finished result or a car still circulating, and it will not call a car lapped on the strength of a lap it had not finished yet. A car still running and one lap behind the winner on paper gets a dash, because it was on the winner's lap in the real race. A car still running and two laps behind gets **+1 L**, the honest figure. Cars that had already taken the flag are counted straight.

So a dash means "no reliable gap here", never "lapped". Races logged before the app started recording that distinction are read the same cautious way, so updating fixes the old rows in your log too, turning a wrong **+1 L** into a dash.

## Multiclass races

In a multiclass race the **RESULT** in the list is your position in your own class, over the size of your own class. The grid you open is the whole field, every class together, ranked overall. The two are supposed to disagree: fourth in class can be twelfth on the road.

Each row in the grid carries its own class with its own colour dot, so the classes are easy to pick apart. **GAP** measures against the overall winner of the race, not against the winner of each class, so the leading car of a slower class shows a real deficit instead of a dash.

## What this screen does not carry

Championship points, money, sponsor payouts and rating changes are not here. Those are on **Results** for the race in question and in **Championships** for the season. This is only the sporting record: who finished where, in what, and how fast.

There is no lap-by-lap breakdown. **BEST LAP** is the fastest lap each driver set, and that is as deep as the log goes.

If an opened race ever says **No per-driver data for this race.**, that race was logged without its grid and only the summary line survives.

## The number in the top right corner

On this screen, like every other, the top right shows your name with the label **REP** and a four-digit number under it. That number is your **Rating**, not your reputation points. The label is in the wrong place, and it will be corrected. Until then, read that corner as your Rating.

**Times** shows neither number. Your rating race by race is drawn on **Profile**, under **Career arc**, from the same log this screen lists.

## If something looks wrong

- **"Everyone behind me is marked as lapped."** They should not be, and a dash in **GAP** is not that claim: it means the app could not measure the gap safely. Real **+1 L** on cars that finished right behind you is old behaviour; update, and the old rows in your log read correctly too.
- **"This row won't open."** No arrow means no grid was stored for that race, either because it ran before the app kept per-driver rows or because the field could not be read when it was scored. Nothing will bring them back for that one.
- **"It says No races yet and I have raced."** That message covers both an empty log and a save the app has not managed to read. Check that the right profile is loaded and that **Hub** shows your career; if it does and **Times** stays empty, **Settings** → **Support** → **Activity log** says why.
- **"A car below me has a lower RACE TIME than mine."** It ran fewer laps. Race time is the sum of a driver's laps, so it only compares between cars that covered the same distance. **GAP** is the column that compares.
- **"My best lap here is not the one I remember setting."** The app does not time your laps. It records the fastest lap Automobilista 2 credits each driver with, so whatever the game counts as a valid lap is what lands here. Only laps from the race count: a quicker lap you set in practice or qualifying stays out.
- **"My earliest races are gone."** The log keeps the last 80. Older races drop off as new ones arrive.
- **"The track name reads oddly."** Circuit and layout come straight from Automobilista 2, so a layout with a year in its name arrives with the year attached.
- **"A driver's BEST LAP reads —."** The game never credited that car with a valid race lap, which is what an early retirement looks like here.
- **"My old races show my new driver name."** That is deliberate. The log follows your current identity instead of freezing the name you used at the time.

## See also

- [[Reading-Your-Results]]
- [[Championships]]
- [[Hub]]
- [[Profile]]
- [[Glossary]]
- [[Where-Your-Save-Lives]]
- [[Troubleshooting]]
- [[Known-Limitations]]

---

**English** · [Español](ES-Times) · [Português](PT-Times) · [Italiano](IT-Times) · [Deutsch](DE-Times) · [Français](FR-Times) · [Русский](RU-Times) · [한국어](KO-Times)

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._

_This wiki is regenerated from the app itself; edits made here are overwritten._
