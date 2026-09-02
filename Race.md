# Race

**Race** is your calendar. Every dated round you are allowed to see sits here, grouped by day, and this is the screen where you press the button that starts one.

The tab does not appear at all until you have run or skipped the calibration race. See [[The-Calibration-Race]].

## What is on the screen

The header reads **Real series · Calendar**, and under it **Continuous clock · manage your schedule**, then **Phase** and a number. That number is your career level, the same one **Tree** draws as **L1** to **L7**.

Below that, **YOUR COMMITMENTS** and a count: **{{enrolled}} enrolled · {{clashes}} clashes**. Enrolled means rounds you are expected at and have not run yet; clashes means how many pairs of them fall on top of each other.

In the middle sits the **TODAY** pill with the weekday, date and year. The list already opens on today when you arrive; click the pill to come back to it after scrolling.

On the right are the time controls: day, month and year pickers with **GO TO DATE**, then **NEXT AVAILABLE** and **NEXT ENROLLED**. They all open the same two-step confirmation. Everything about how they behave, what a jump costs and how the clock works is on [[The-Clock-And-The-Calendar]].

Then the filter bar, then the day list. A **SEASON RESULT** card can be stacked in the bottom-left corner, and once you scroll near the bottom a **Jump to year {{year}}** button appears in the bottom-right.

## Reading a round card

The top line carries the round number as **R07**, a coloured dot with the car class beside it, and a short bar to the right of the class. That bar is **Hype** — hover it and it names the number. Hype is how well attended that particular round is. A good result at a busy round is worth more Rating than the same result at a quiet one; a bad one is not punished harder for it, and it never changes the money. The prize on the card is the same either way.

The big line under it is the championship. Below that come the region and circuit, the format, the length, and **Grid** with the number of cars that will be on track.

The last line is the money and the button: a gold **PRIZE** chip and, when you can enter, a filled **ENTER →** pill. A card with no **ENTER** pill is a card you cannot start today, and the chip on the right tells you why.

Hover a card for about half a second and a strip of up to four cars from that class slides up over the bottom of it. It is a look at the machinery, nothing more — it is not your grid and not your car.

### The status chip

Every card carries exactly one chip in its top-right corner.

| Chip | What it means |
|---|---|
| **Upcoming** | Dated ahead of you, open, and you are not enrolled in that series. |
| **Enrolled** | You are in that series' season. The round is expected of you. |
| **Clash** | Enrolled, and it overlaps another enrolled round. Drawn in amber with a ⚠. |
| **Completed** | You raced it. |
| **DNF** | It resolved without you, or you retired from it. |
| **Past** | The date is behind you and you were not enrolled. It is gone; there is no way back to it. |
| **Elsewhere** | You already raced today, at another circuit. It clears when the clock moves on. |
| **Locked** | Something you do not have yet. See below. |
| **By invitation** | A closed grid. Hover it: *Closed grid — teams hire from the Market. Sign a contract to race here.* |

Rounds that are locked, DNF'd, out of reach for the day, or previewed from next season are cross-hatched with diagonal stripes, so an unavailable weekend reads as one from across the screen without having to find the chip. Completed, DNF, **Elsewhere** and **NEXT SEASON** cards are faded on top of that; a locked one keeps its full contrast.

### The badges

Badges sit on the left of the top line, next to the class, and a card can carry several.

| Badge | What it tells you |
|---|---|
| **Enrolled** (small, next to the class) | You are in that series, shown on rounds whose status chip already says something else — a completed round, or one further down the season. |
| **MULTICLASS** | More than one championship shares that date and circuit and they run together. The **Grid** number then counts the whole meeting, not just your class. |
| **SUPERLICENSE TEST** | The round is a one-off test that earns a superlicense. Hover: *Win this one-off test to earn the superlicense it guards*. See [[Superlicenses]]. |
| **NEXT SEASON** | A round from next year's calendar, shown as a preview. Never clickable. |
| **Free time · no clock** | A historic round. It does not move the date and it never clashes with anything. See [[Memories]]. |
| **SPECIAL** | A special event injected into the calendar. See [[Special-Events]]. |

### Format, length and points

The format is one of **Sprint**, **Feature** or **Endurance**. Next to it, **(1/2 points)** in amber means that round pays half points into the championship. It is worth reading, because it is decided per round: a series that is sprints from start to finish scores in full and carries no such warning, so the absence of the badge is as informative as its presence.

The length is either laps or a time — **42 laps**, **45min**, **2h**, **1h30**. That is the full reference length of the round. What you actually drive is a percentage of it that you choose on the next screen.

A ⇄ next to the circuit means that round is not being run at its authored track. You are missing a DLC, so it moved to a stand-in. Hover the arrows and it names the circuit it replaced and the product that is missing. The round still counts for everything. See [[DLC-And-Missing-Content]].

### Why a round is locked

Four different things produce a **Locked** chip, and they have different answers.

- **Your career level is below the series.** Nothing on the card says so, because there is nothing to fix in the moment — it opens when your level reaches it. XP raises your level; see [[Glossary]].
- **A superlicense you have not earned.** The card shows a gold **Requires superlicense** chip. When the test that opens it is on the calendar the chip is clickable: it clears your filters, scrolls straight to the test's card and flashes it gold for a couple of seconds.
- **Content you have not installed.** The card shows **Requires DLC** with the pack name when it is known. This is for a series or a circuit with no possible stand-in — anything that could be substituted already was, and carries the ⇄ instead.
- **A historic series whose car you do not own.** Era rounds are not gated by level. They open when a car of that class is in your garage, and until then they sit locked with the **Free time · no clock** badge on them.

**By invitation** is separate from all of that. Those grids are closed: no amount of level, licence or money gets you in, and neither renting nor buying a car does. The only door is a contract with a team in that series, from [[Market]]. Time jumps know it too — **NEXT AVAILABLE** will never land you on one while you have no contract.

## What opens a round is your level, not the number in the corner

This is worth saying plainly, because the top right corner of the app invites the opposite conclusion.

That corner shows the label **REP** followed by a four-digit number. **That number is your Rating, not your reputation points.** The label is in the wrong place and it will be corrected. Nothing on this screen reads it: no round on the calendar unlocks because your Rating went up. Your career level opens rounds, a superlicense opens the gated ones, and a contract opens the closed ones.

Your Rating still matters here, just later — it is what teams read when they decide whether to offer you a seat, and a seat is how you get into a closed grid. Your reputation points are the small number in **Market** under **REPUTATION**. [[Glossary]] has the full split.

## Filters

Three groups, left to right.

**Status** — **All**, **Available**, **Enrolled**, **Locked**. **Available** is the useful one when the list gets long: it leaves only rounds you could start right now.

**Era** — **All**, **Current**, **Historic**. Historic means a pre-2000 series, the ones badged **Free time · no clock**.

**Discipline** — one chip per discipline present in your calendar: **Single-seater**, **Touring**, **GT**, **Endurance**, **Entry**, **Offroad**. These are multi-select; picking two shows both.

A **Clear** button appears as soon as any filter is set, and filtering everything out gives you **No races match these filters** with a second **Clear** underneath. Your choice survives leaving the tab and coming back, but not restarting the app.

## Why Race and Tree can file the same cars differently

They are sorting two different things, and it shows up as a colour and a filter that disagree.

**Tree** is a shelf of **car classes**. A row there answers "what kind of car is this". **Race** is a list of **championships**. The dot and the discipline filter here answer "what kind of racing is this season". Most of the time those give the same word, which is why the disagreement is startling when it happens.

The clean case is endurance. **GTE** sits in the **GT** row of **Tree**, because a GTE car is a GT car. But **WEC LMGTE Pro** is an endurance championship, so its rounds in **Race** carry the purple **Endurance** dot and turn up under the **Endurance** filter, not **GT**. Both are correct about their own question.

A handful of classes are simply filed oddly in **Tree** and do not match any championship they run in: **Copa Truck** sits in the **GT** row, **Sprint Race** in the **Offroad** row, **Copa Uno** in **Entry** while its championships are **Touring**. If you are hunting a specific round, go by the **Race** filter, which follows the championship. If you are looking at what you can drive next, go by **Tree**.

## The days

The left column of each band gives the day number and month. When a day holds more than one card it also says **One race per day**, which means what it says: race one and the other becomes a **DNF**.

An accent bar labelled **TODAY** marks where you are. Days above it are dimmed. Days where every round is settled — raced or written off as a DNF — get a soft grey backing so a closed weekend reads as done at a glance.

Some days have no cards and still carry a label. The day the transfer window opens is marked **Paddock open** in grey, and every day of the decision week is marked **Teams are deciding** in gold. Those are the market's dates, drawn day by day so a stretch of preseason does not read as a week where nothing happens. See [[Paddock]] and [[The-Driver-Market]].

At the bottom, after a **SEASON {{year}}** divider, you get a preview of next year's opening rounds — up to six of them, each badged **NEXT SEASON**, dimmed and unclickable.

The full rules on what a "day" means, why two rounds days apart can still clash, and what a missed round costs are on [[The-Clock-And-The-Calendar]].

## Entering a race

Clicking a card with an **ENTER →** pill does one of two things.

If that round would run over a round you are already committed to, you get **Schedule conflict** first: *You already have {{series}} that day. Racing this will mark that race as a DNF. Continue?* Your options are **Race anyway** and **Cancel**. Nothing is spent and nothing is lost until you choose.

Nothing stops you entering a round dated months ahead. Racing it drags the clock to its day, and every round you were enrolled in between here and there is written off as a **DNF** — with the same reputation and contract consequences as any other no-show. Unlike a time jump, this route shows you no list of what you are about to miss; the **Schedule conflict** dialog only looks at races that overlap the one you clicked. If you are jumping a long way, use **GO TO DATE** or **NEXT AVAILABLE** first and read what the dialog says it will cost. See [[The-Clock-And-The-Calendar]]. Historic rounds are the exception: they never move the date.

Otherwise it takes you straight to the pre-race screen. That is where you pick your car and your livery, where **PER-RACE COSTS** prices the weekend and **YOU PAY** gives the total, and where the entry fee is actually charged. The card on the calendar shows the **PRIZE** the winner takes, never what entering costs you — those live on the next screen. See [[Pre-Race]] and [[Money]].

### Race length is picked on the pre-race screen

The length printed on the calendar card is the round's reference length. The selector called **RACE LENGTH** on the pre-race screen scales it: **5%**, **10%**, **25%**, **50%**, **75%**, **100%**, with the distance you will actually drive shown underneath in large type.

On a calendar round the percentage shortens the race and nothing else. The **PRIZE** on the card is what the winner takes at any length, and what you are paid for your finishing position is not divided by the percentage you picked. A shorter race buys you a shorter evening, not a smaller cheque. Special events work the other way round — there the reward does scale with the length you choose. See [[Special-Events]].

Two things can take the choice away from you, and only two.

The percentages that would produce a race shorter than three laps or eight minutes are greyed out, and hovering one says *< 3 laps* or *< 8 min*. In a short club round that can leave only **100%** available, which looks like a locked selector but is not one.

The second is a race whose length is fixed on purpose, because there the distance is the point of the exercise. Three of them exist: the calibration race, badged **ASSESSMENT: ALL FIXED**; a tryout, badged **Tryout — team car**; and a one-round stand-in drive you accept from **Inbox** with **Take the drive**, where the team hands you its car. Those three, and nothing you reach from this calendar.

In particular, **signing a contract does not fix your race length**. It used to — a works seat froze the selector at 100%, which is why the same championship let you choose a length in a privateer first season and then took it away the year you signed. That is fixed. A team assigns your car and your livery; the distance stays yours in every seat, because it compresses your real playing time rather than describing the seat. The pre-race tutorial tip still reads *Shorter races pay less but cost less time. Some contracts fix the length.* On a calendar round only the saved time is still true: the smaller pay and the contract lock are both gone.

### After you press launch

The app steps aside and **Race launched** appears: *Switch to Automobilista 2 to drive. Your result appears here once the race settles.*

Crossing the finish line is not the last step. When the result lands the screen changes to **Race scored**: *Your result is in. Exit the race in Automobilista 2 to get back to the main menu, and it opens here.* Leave the session in the game and the results screen opens by itself. If the game closes or crashes on the way out, the result is shown anyway rather than left stranded. See [[Reading-Your-Results]].

## Season result cards

When a championship you were in finishes its season, a **SEASON RESULT** card appears in the bottom-left corner with the series, the year, **Your finish** as a position or **DNF**, and the **Champion**. Up to three stack at once.

**GO TO NEXT EVENT** on the card jumps you to that championship's next round without hunting for it in the list — through the same confirmation as any other jump. **Dismiss** (✕) removes the card for good; it does not come back when you reopen the app.

## If something looks wrong

- **"I can't change my race distance any more, and I could last season"** - the length selector is on the pre-race screen, not here, and a contract no longer locks it. Check whether the percentages you want are greyed out for being under three laps or eight minutes, and whether you are in a calibration race, a tryout or a stand-in drive, which are the three that do fix it. The tutorial tip that says contracts fix the length is stale.
- **"The discipline in Race doesn't match the one in Tree"** - **Tree** files car classes, **Race** files championships. A GT car running an endurance season is **GT** in one and **Endurance** in the other, and both are right. A few classes are also plainly misfiled in **Tree**; the **Race** filter follows the championship.
- **"The discipline filter hides a round I know is there"** - it filters by the championship's discipline, so **WEC LMGTE Pro** is under **Endurance** even though the class beside it reads GTE. Press **Clear** and scroll.
- **"I clicked Enter and nothing happened"** - it should always open the pre-race screen. If the screen does not change, nothing has been charged; note the round and report it. See [[Reporting-A-Bug]].
- **"A round I can afford says Locked and won't say why"** - money never locks a card here. It is your career level, unless the card also shows **Requires superlicense** or **Requires DLC**. Historic rounds unlock by owning a car of that class instead.
- **"This series is unlocked in Tree but I can't enter it in Race"** - closed grids show **By invitation** and are never clickable. The way in is a contract from **Market**. **Tree** shows what exists at your level, not what will let you in.
- **"The prize on the card is much more than I got paid"** - **PRIZE** is what the winner takes. What you earned, minus what the weekend cost, is on the results breakdown.
- **"I chose 25%, so is my prize cut to a quarter?"** - no. On a calendar round the length percentage changes the distance and not the money. Only a special event scales its reward with the length you pick.
- **"I won my round and only got half the points"** - the card said **(1/2 points)**. Some rounds score at half rate, and it is decided per round, not per series.
- **"MULTICLASS says Grid 36 but my class only had a dozen cars"** - the grid number on a multiclass card counts every car at the meeting. Your class is a slice of it, and the results screen ranks you inside your own class.
- **"NEXT AVAILABLE is greyed out"** - there is no enterable round left ahead of you this year. Scroll to the bottom of the list and use **Jump to year {{year}}**.
- **"My filters were still set when I came back"** - that is deliberate. They survive tab changes, and reset when you restart the app. **Clear** resets them now.
- **"A round moved to a circuit that isn't on its calendar"** - the ⇄ badge next to the track name. You are missing the DLC for the authored circuit and the round moved to a stand-in. Hover it for the original and the pack.
- **"I raced this morning and now everything else today says Elsewhere"** - one race per day, and you cannot be at two circuits. Those cards come back to normal when the clock moves on.
- **"I entered a race in September and lost half a season of rounds"** - racing a round moves the clock to its date, and everything you were enrolled in on the way becomes a **DNF**. Entering a distant round warns you about overlaps only, not about the months in between. The jump dialog is the one that lists them.

## See also

- [[The-Clock-And-The-Calendar]]
- [[Pre-Race]]
- [[Reading-Your-Results]]
- [[Tree]]
- [[Championships]]
- [[Superlicenses]]
- [[The-Ladder-And-Series-Access]]
- [[Market]]
- [[Memories]]
- [[Special-Events]]
- [[DLC-And-Missing-Content]]
- [[The-Calibration-Race]]
- [[Money]]
- [[Glossary]]

---

**English** · [Español](ES-Race) · [Português](PT-Race) · [Italiano](IT-Race) · [Deutsch](DE-Race) · [Français](FR-Race) · [Русский](RU-Race) · [한국어](KO-Race)

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._

_This wiki is regenerated from the app itself; edits made here are overwritten._
