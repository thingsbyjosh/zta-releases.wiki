# The Clock and the Calendar

Your career runs on a real dated calendar, and the date only moves when you move it.

## Where the date lives

**Race** is the calendar. Its header reads **Real series · Calendar** with the line **Continuous clock · manage your schedule**, and the pill on the right shows today: weekday, date and year. Click that pill and the list scrolls back to today; the accent bar labelled **TODAY** marks the same spot in the list. **Hub** repeats the date next to **Next races**.

The dates are real dates. Leap years exist, every round falls on a real weekday, and when a season rolls over each round keeps its place in the month rather than its number: a race on the third Sunday of June stays the third Sunday of June next year, even though that is a different date.

The list is grouped by day, oldest first, with the day's number and month in the left column. Past days sit above **TODAY**, dimmed. At the bottom, after a **SEASON {{year}}** divider, you get a preview of next year's opening rounds, each badged **NEXT SEASON**; they are dimmed and you cannot click them.

## Nothing moves the clock but you

Real time does not touch your career date. Leave the app open for a week and it is still the same day when you come back. Two things move it: racing, and jumping.

Finishing a round moves the date to that round's day. If the round you race is weeks ahead of where you were, the clock jumps those weeks with you, and everything below about missed races applies.

Everything else goes through the same dialog, **Jump forward in time**, reached from:

| Control | Where | Lands on |
|---|---|---|
| **NEXT AVAILABLE** | **Race** header, and **Hub** while you are enrolled in something | The next race you could actually enter — or the first day of the decision week, when that comes first |
| **NEXT ENROLLED** | **Race** header | The next round of a series you are already in |
| **GO TO DATE** | **Race** header, after the day / month / year pickers | The first race on or after the date you picked |
| **Jump to year {{year}}** | **Race**, once you scroll near the end of the list | The first round of that season |
| **GO TO NEXT EVENT** | A **SEASON RESULT** card | The next round of that championship |
| **Go to next event of this championship** | **Season end** | The same |

The clock never runs backwards. There is no control that takes you to yesterday, the year picker starts at the current year and runs eight years ahead, and the month and day lists shrink so you cannot choose a day that has already gone. If you manage to set one anyway, **GO TO DATE** greys out and tells you: *Pick a date in the future, not one that already passed.*

Two details about **GO TO DATE** that are easy to miss. Choosing a date does nothing on its own — only the button opens the dialog, so you can change your mind in the pickers as often as you like. And the date you pick is a floor, not a destination: if that day has no race, you land on the first attendable race after it. The dialog always names the day you will actually land on, so read that line rather than assuming.

Where you land is the start of the race weekend, not the race day. A **Karting & Club** round lands you on race day; a **Professional** or **Works** weekend lands you two days before it. That is deliberate — you arrive in time to enter, not the morning of a race you already missed. A jump always moves the clock at least one day and never past the race day, so a weekend that has already begun still leaves you inside it.

## The jump dialog, line by line

It takes two clicks on purpose. The first screen tells you what the jump costs, and only the second one moves anything.

The first line is always **You'll land on {{weekday}}, {{date}} {{year}}.** Under it, when they apply:

- **That crosses into a new season.** The year change and everything it settles happens inside this jump. See [[Season-Rollover]].
- **You will jump over the decision week of {{date}}, when the seats up for grabs are settled. It gets decided without you.** The week still resolves on schedule; you simply read the result when you arrive.
- **Races you'll miss**, a red block listing every round you would skip, grouped by class, each with its series, circuit and date.

If you would skip nothing, you get **Between now and then you're not enrolled in anything. Nothing lost by jumping there.** instead.

**Continue** takes you to **Jump to {{weekday}}, {{date}} {{year}}? This can't be undone.** and **Confirm jump** is the click that moves the clock. **Back** returns to the first screen.

Two things it can say instead. **There's no race ahead to jump to right now.** means nothing resolved — for **NEXT ENROLLED** that usually means you are not enrolled in anything at all, and for **NEXT AVAILABLE** that neither a race nor a decision week is left ahead of you. **The jump didn't go through. Try again.** is a failed command, not a rule; press the button again.

## What a missed race costs

The warning says it plainly: *These races will count as a no-show. Each one means a DNF in the standings, a hit to your reputation and a contract penalty. Miss enough and you risk losing your seat before the season ends.*

What happens underneath is that the round runs without you. The AI drivers race it, the championship table gets its points, and you are entered last with none, flagged **DNF**. That round is gone; there is no way back to it.

The rest depends on whether a contract sits behind that seat. A round you are contracted for also knocks your Rating down and counts against your season with the team, and once you have stacked up enough of them the contract tears itself up on its own — which costs reputation points and a break fee on top. A round you entered on your own money costs you the standings and nothing else.

One word in that warning is worth correcting, because it is the same mix-up the app makes in its top right corner. The number a no-show moves race by race is your **Rating**, the four-digit one. The corner of the app shows that four-digit number under the label **REP**, and that label is wrong: it is your Rating, not your reputation points. It will be corrected. Your reputation points are the small number in **Market** under **REPUTATION**, and the only thing here that touches them is a contract breaking. [[Glossary]] has the full split.

## One race per day, and what "day" means

When a day holds more than one card, the day column says **One race per day**. It means what it says, and it has teeth: race one and the other becomes a **DNF**.

But a round does not only occupy its race day. It occupies its weekend, and how much of the weekend it takes depends on how high the series sits on the ladder — not on what the cars are. **Paddock** prints **TIER {{n}}** on each series and **Tree** names the same seven steps, so that is where you check which row a championship falls into.

| Where the series sits | Days it takes |
|---|---|
| **Karting & Club** | Race day only |
| **Grassroots** through **International** | The day before, and race day |
| **Professional** and **Works** | Race day and the two days before it |
| Any round run over 24 hours | Most of the week around it, whatever the tier |

So two races on different days can still clash, which is the usual reason a conflict appears where you expected none. The one exception in the other direction: two rounds at the same circuit on the same day both stay open if their start times are far enough apart for you to do both. Different circuits on the same day never work, however far apart the start times are — you cannot be in two places.

You see all of this three ways. Rounds that clash carry the amber **Clash** chip, the header counts them under **YOUR COMMITMENTS** as **{{enrolled}} enrolled · {{clashes}} clashes**, and clicking a clashing round stops you with **Schedule conflict**: *You already have {{series}} that day. Racing this will mark that race as a DNF. Continue?* Your choices are **Race anyway** or **Cancel**. Nothing is lost until you pick.

After you have raced, the rest of that day's rounds at other circuits go **Elsewhere** for the remainder of the day. They do not come back: move the clock on and they are simply behind you. A second round at the **same** circuit stays enterable if its start time leaves room after the one you ran.

Historic rounds are outside all of this. They carry **Free time · no clock**: they do not move the date, they never clash with anything and nothing clashes with them, so a legacy round can sit on the same weekend as a real one and cost you nothing. See [[Memories]].

## Contracts and your calendar

Signing enrols you in that series' whole season, with the entry fee covered by the team. Every round of it appears on your calendar marked **Enrolled**, and every one of them is now a race you are expected at.

Which season, though, is the part that catches people out. **Paddock** says it in its header: **Signing for {{year}}**. Sign during the transfer window and that year is the next one, so nothing lands on your calendar the day you sign — the rounds arrive when the clock crosses 31 December. Only a deal for the season you are already in enrols you on the spot.

An offer whose season overlaps a season you are already in carries the ⚠ **Calendar conflict** chip, and hovering it lists them: **Clashes with: {{list}}**. It reads the whole season rather than only the next round, so a collision that does not happen until August is already flagged in February. It is drawn in **Market**, not on a seat sheet in **Paddock**, and it is hidden only on offers you have already declined — a courted or rating-locked offer still shows it, just dimmed with the rest of the card.

The chip has one blind spot, and it is the one that matters. It weighs the offer against the rounds you have **left this year**. Sign in September and most of the season is already behind you; sign in decision week and there is almost nothing left to collide with, and the deal is for next year anyway. So an offer signed in the window can come back clean and still hand you a diary full of clashes in March. Before you sign in the window, open each series in **Championships** and compare the round dates listed under **THE SEASON**.

Nothing caps how many contracts you hold unless one of them is exclusive. Four contracts is four full calendars laid on top of each other, and no dialog will stop you assembling them one at a time — each signing only checks the seasons you already had. If the diary looks impossible after the fourth, that is the diary you built; the way out is a season of DNFs or tearing something up.

And tearing something up does not clear the diary. Breaking a contract takes away the seat, the salary and the team, and it charges you the break fee and the reputation hit — but the enrolment stays. Those rounds keep appearing as **Enrolled** for the rest of the season, and skipping them still writes a **DNF** into that championship's standings. What they no longer do is damage your Rating or cost you a seat you no longer hold.

The year change is what clears it. At the rollover only contracted series with a season still to run come back enrolled, entry covered. Anything you were racing on your own money starts the new year off your calendar, and you enter it again by entering a race.

## Preseason and the market dates

The day rail carries the market's own dates, because they are days you may need to be present for even though there is no race on them.

1 September gets a single row marked **Paddock open**: the transfer window is open from that day. The window itself is not drawn day by day — three and a half months of empty rows would bury the calendar — so that one row is all you get for it.

The decision week is drawn day by day, because those are the days that decide your next season. It starts on 15 December, and every day from there to the end of the year carries **Teams are deciding**. Reading it as a week is what catches people out: it does not stop after seven days, it runs to 31 December.

Your first season runs its own compressed cycle in front of that. The window is open from day one, so 1 January carries **Paddock open**, and a seven-day decision week runs from 15 February. That one does close after seven days, and the ordinary 1 September and 15 December marks are still there later in the same year.

**NEXT AVAILABLE** treats the first day of a decision week as a destination in its own right, so if it falls before the next race you can enter, that is where the jump stops. Without a seat that is the one date of the year worth being present for, and this is what stops the jump flying over it into January.

Offers age while the clock moves, and a jump ages them all at once. An offer card says **Expires in {{n}} wk** and its mail says **{{n}} weeks to reply**; past that it becomes **Offer expired**, with the reason spelled out — *The time to reply ran out, so this seat is no longer yours to take*, or *This offer belongs to a transfer window that has already closed*. Jumping four months forward to reach a race is also jumping past every open offer on your desk. See [[The-Driver-Market]] and [[Paddock]].

Crossing 31 December always runs the season rollover, on the spot, once per year crossed. There is no way to advance past it and settle it later. See [[Season-Rollover]].

## Special events run on a different clock

The career clock is yours. **Special events** run on real-world time from our servers, which is why their cards count in real days — **STARTS IN {{count}} DAYS**, **LIVE · {{count}} DAYS**, **FINISHED** — and why advancing your career by six months does not open or close a single one. Because the window comes from the server rather than your machine, a PC clock set wrong does not open an event early or shut it late either, and the countdown keeps running correctly while you play offline. See [[Special-Events]].

## If something looks wrong

- **"I cancelled my contract and the races are still sitting on my calendar"** - that is how it works. Breaking a contract removes the seat, not the enrolment; those rounds stay **Enrolled** until the year turns over. Skipping them still puts a **DNF** in the standings, though it no longer touches your Rating.
- **"The market never warned me my calendar would clash"** - the ⚠ **Calendar conflict** chip weighs the offer against the races you have left this year, and a deal signed in the transfer window is for next year. In September and December there is barely anything left to collide with, so the chip stays quiet and the clashes surface in March. Compare the round dates under **THE SEASON** in **Championships** before you sign.
- **"I got a DNF for a race I never entered"** - you were enrolled in it. A contract enrols you in that series' whole season, and the enrolment outlives the contract.
- **"I signed and nothing appeared on my calendar"** - check **Signing for {{year}}** in the **Paddock** header. A window deal is for next season; its rounds arrive when the clock crosses 31 December.
- **"Two races on the same day and one became a DNF"** - one race per day, and a round occupies its whole weekend, not just its date. The **Schedule conflict** dialog named the race you were giving up before you confirmed.
- **"These two are days apart and the app still calls it a clash"** - the higher the series sits on the ladder, the more of the weekend it takes. A **Professional** or **Works** round holds race day and the two before it, and a round run over 24 hours holds most of the week.
- **"I signed four deals and now every weekend is a conflict"** - nothing limits how many contracts you hold unless one is exclusive, and each signing only checks the seasons you already had. Compare the calendars yourself before signing the next one.
- **"The decision week is still running and it is nearly January"** - the December one runs from 15 December to the end of the year, not for seven days. Only the 15 February week of your first season closes after seven.
- **"I jumped to the next race and came back without a seat"** - the **Races you'll miss** list on the first screen of the jump is what that jump costs. Enough missed contracted rounds ends the contract by itself.
- **"I picked a date and nothing happened"** - the pickers do not jump. **GO TO DATE** does, and it stays greyed out until the date is complete and in the future.
- **"GO TO DATE put me somewhere else"** - the date is a floor. With no race on it you land on the first race after it, and the dialog names that day before you confirm.
- **"NEXT ENROLLED says there's no race ahead"** - you hold no enrolment with a round still to come. Use **NEXT AVAILABLE**, which looks at everything you could enter.
- **"My championship disappeared on 1 January"** - only contracted series with a season left carry over. A series you were entering on your own money starts the year off your calendar; enter one of its races and you are back in it.
- **"The event says three days left but my career is in August"** - special events run on real time, not career time. Your career date has no effect on their windows.

## See also

- [[Race]]
- [[Hub]]
- [[Contracts]]
- [[The-Driver-Market]]
- [[Paddock]]
- [[Season-Rollover]]
- [[Championships]]
- [[Memories]]
- [[Special-Events]]
- [[Glossary]]

---

**English** · [Español](ES-The-Clock-And-The-Calendar) · [Português](PT-The-Clock-And-The-Calendar) · [Italiano](IT-The-Clock-And-The-Calendar) · [Deutsch](DE-The-Clock-And-The-Calendar) · [Français](FR-The-Clock-And-The-Calendar) · [Русский](RU-The-Clock-And-The-Calendar) · [한국어](KO-The-Clock-And-The-Calendar)

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._

_This wiki is regenerated from the app itself; edits made here are overwritten._
