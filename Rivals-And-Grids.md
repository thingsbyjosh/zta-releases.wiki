# Rivals and Grids

Who lines up with you, how many of them there are, how fast they go and how they race.

## The grid is written before the game starts

Every class the career runs has its own field of named drivers. The app writes those fields into `UserData\CustomAIDrivers` in your Automobilista 2 folder each time you press **Play**, a moment before Steam opens the game.

Automobilista 2 reads that folder once, while it loads, and never looks at it again. Almost everything else on this page follows from that one fact. A signing, a retirement, a new car limit or a switch to another career profile reaches the track on the next launch, not on the next race.

When the app knows the line-ups on track have fallen behind, it says so on the top bar: **The grids on track are out of date** — *Drivers have changed seats since AMS2 started. The game only reads the grids when it launches, so restart it to race against the new line-ups* — with a **Restart AMS2 now** button. It never offers that during a race you have already launched.

## Who is out there

Three kinds of driver share your grid.

**The real field of the series.** The people who actually raced that championship, with their own names and their own flags. In the seasons that ship with a pinned line-up — historic and modern alike — each driver also keeps their own car number and their own livery for the whole year, so the car beside you does not change colour from one round to the next. Those line-ups are held in the order the real season finished, so when a grid has to be trimmed, the drivers left out are the ones who placed lowest that year. Team names are the ones Automobilista 2 uses for those cars, not the real-world brand.

**The cast that grows up with you.** A generation of invented drivers starts in karting the same year you do and climbs as far as their own ceiling allows. Some reach the top with you; others stall in the lower cups and fade out. Four of them follow you from series to series and write to your **Inbox**: Lucia Vega, Kenji Mori, Thiago Rocha and Amara Diallo. Lucia only races modern series, so a period season will not put her in front of you. Their talent is innate and does not grow with the years — what grows is how well known they are. They age and retire alongside you.

**Drivers the world invents.** Seats emptied by retirements and promotions get filled from below by rookies aged seventeen to twenty-two. Their names are recombined from real first names and surnames of the same nationality as the people already racing that series, so a Brazilian series produces Brazilian rookies rather than a random name out of a bag.

You can read the whole cast without launching anything. **Paddock** shows who drives where and until when, and which seats are open. **Times** keeps the full grid and lap times of every race you have run. **Championships** has the table. **Profile** shows your closest rivals with the head to head, and the world ranking.

## Names, flags and numbers

Each driver goes into the game with a name and a country code. Automobilista 2 throws away a code it does not recognise without a word, and the driver then races under the wrong flag. So every country is checked before a grid is written, and the common alternate spellings of a country are translated into the code the game does understand.

The rating beside a rival's name in **Profile** and in the world ranking is on the same scale as yours. One label to keep straight while you read it: the top right corner shows **REP** followed by a four-digit number, and that number is your Rating, not your reputation points. The label is in the wrong place, and it will be corrected. Your reputation points are the small number in **Market**, under **REPUTATION** — see [[Glossary]].

If the app ever shows you a code where a name should be, that is a driver the world invented to fill an empty seat, and their name failed to build. They only exist from your second season on, once retirements start, which is why nobody sees this in season one. It is worth reporting: see [[Reporting-A-Bug]].

## How many cars

Each class runs the size of the championship it represents, and one number decides it: the seats the race asks for and the drivers written into the grid file are always the same count. That matters more than it sounds. Too few names and the game fills the rest of the grid with its own generic AI. Too many and the game picks which of ours drive, differently from one round to the next, so the championship would not be run by the same people all season.

Two things trim that number down. A class cannot field more cars than it has liveries — you cannot line up a car nobody painted — and it cannot field more than the people available to sit in them, so a class whose championship is enormous may still run a smaller field.

The pre-race screen tells you the answer before you go out: **Grid** and the number, on the same line as the track name. Each race card on **Race** carries it too.

**Settings** → **Performance** → **Most cars on track** is yours, and it is a setting about your PC rather than about racing: **No limit**, 32, 24, 20 or 16. *Bigger grids are trimmed to this number. Smaller ones are left alone, and a multiclass weekend shares the limit between its classes.* It takes effect on the next launch — after you change it the note turns amber and says so, and tells you to restart the game if it is open right now.

A multiclass weekend counts as one meeting, not as several championships stacked up: the total is the meeting's, split evenly between the classes present, and the class that can field the fewest cars caps everyone's share. With only a handful of seats per class in a four-class meeting, not every regular makes every race. That is endurance racing.

One seat on the grid is yours. When you sign for a team you take one of its cars, so the driver who had it stops racing it: your livery is swapped for a free one, which keeps the field full. If nothing is free it stays as it was, because an empty slot gets filled by a generic AI car and that is worse.

## How fast they are

Two separate things decide the shape of a field. The class decides how wide it is; the drivers decide the order inside it.

Every class has its own spread — how much slower the last car laps than the first. A beginner one-make school arrives strung out; a professional field arrives nose to tail. The grid is dealt across that window by position: the ace at the top, the midfield at the class's real midpoint, the backmarker on the class floor. The state of your world decides who sits where, never how slow the field gets, so a beginner grid delivers the same fight on a five-season save as on day one.

The car counts too, and the car belongs to the team, not to the driver. Both cars of a team carry exactly the same equipment, so there is no such thing as your team mate getting the better one, and an average driver in strong material finishes ahead of a better one in weak material. In a one-make series — Carrera Cup, the Caterhams, ARC Camaro — that difference is zero by definition: every car is identical and only the driver separates them. In an era of free constructors the spread is enormous and good and bad cars share the same grid. Reliability rides the same axis, so how often you see a retirement depends on what the field is driving.

On top of all of that sits the difficulty number, and it is the one that moves everything at once: raise it and the whole field is quicker and closer together, lower it and the same grid spreads out. That number lives in **Settings** → **Difficulty** — see [[Difficulty-And-Adaptive-AI]].

## How they race

Rivals are not one driver copied down the grid. Each carries their own aggression, defending, consistency, rate of mistakes, starts, wet pace, tyre care, fuel target and the lap they change to rain tyres. That last pair is what stops the whole field pitting on the same lap and switching to wets on the same lap.

**Settings** → **AI aggression** — *How hard rivals attack and defend* — offers **Auto**, **Low**, **Medium**, **High** and **Max**, and its own note reads *Auto scales with your career phase (the higher you climb, the harder the racing). A fixed value applies to every race; gate qualifiers always run at maximum.*

What that control does is worth understanding, because it catches people out. It is the game's global aggression, and the game uses it to re-map the aggression each driver carries — not to switch attacking off. Above **Medium** the re-mapping flattens everyone: at **Max** every rival ends up equally aggressive and the character written into the grid stops existing. **Medium** is the only setting that keeps the full range, which is why **Auto** never goes above it.

Underneath that, no rival is written with zero aggression, on purpose. A field that never attacks is a procession, and timid attacking paired with stubborn defending is precisely the combination that makes a race impossible to overtake in. So **Low** buys you a calmer grid, not a passive one, and someone will still come down the inside.

Lunges also come out of mistakes, which are a separate dial and one the app sets for you: highest in the lower categories, one notch down at elite level. That is deliberate — a rival that never locks a wheel is not racing. What you set in Automobilista 2's own menus does not survive, because the race is rebuilt on launch. If you would rather keep your own numbers, set the **AI difficulty** row of **Settings** → **Race setup** → **Auto or Inherited** to **Inherited**: *Auto: skill, aggression and mistakes come from your Difficulty settings above. Inherited: the AI strength you have set in the game applies. Gate qualifiers still force maximum AI.*

Blue flags follow the car. Single-seaters concede to a car coming to lap them earlier than closed cars do. In a multiclass weekend the slower class does not concede at all: it holds its line. With the fast class arriving constantly, a slower class that jumps aside every time ends up in the gravel on its own.

## Fuel, tyres and pit stops for the AI

The AI lives under the same wear and consumption multipliers you do. **Settings** → **Race setup** holds **Auto race multipliers** — *Scale tyre wear and fuel use to each race's length*. It raises **Tyre wear** and **Fuel usage** on shorter races so strategy still means something, and puts your global setting back after each race.

Refuelling is only banned where the real rulebook banned it. The reason is blunt: forbidding refuelling is a hard rule that binds the AI as well, and a rival that runs dry simply stops on track. Everywhere else it is allowed, which forces nobody to stop — a sprint with no mandatory stop still sees nobody enter the pits. Whether there is a mandatory stop, how many tyres must change and what the pit limit is come from the series and from the round's format: an endurance round always adds the stop and allows refuelling, a sprint drops the mandatory stop. The pre-race screen lists what applies before you go out — see [[Weather-And-Race-Format]].

## Your own Custom AI files

If you already had files in `UserData\CustomAIDrivers`, the app does not destroy them. The first time it touches a slot it moves your file aside and keeps it; from then on it only overwrites its own. A slot that was empty is marked as ours, so a file we wrote can never end up pretending to be your original. If the backup cannot be made, nothing is written for that class at all — a class without our grid is better than you without your file.

**Restore originals** undoes it. It sits in the footer of the **Play** screen, beside the **Low RAM (experimental)** toggle. Hover it and the tooltip says exactly what it does: *The career mod writes its own AI grids to UserData\CustomAIDrivers, backing up any file you already had. This restores your originals and removes the mod's files. Close AMS2 first; the mod will rewrite its grids next time you play.*

It takes two presses: the button, then **Confirm restore**. Automobilista 2 has to be closed. With the game running you get *Close Automobilista 2 first — its files are in use while the game runs* and nothing is touched, and if the app cannot tell whether the game is running it refuses in the same way rather than guess. When it goes through it reports how many of your files came back and how many of ours were removed.

Two things about it that surprise people. It restores until the next launch: pressing **Play** writes the grids again, because that is what building your race means. And it only touches slots that carry our mark — a file in that folder we never wrote is never deleted. To be rid of the grids for good, uninstall: see [[Updating-And-Uninstalling]].

A livery pack that also bundles AI drivers is handled the same way. Install it from **Skins** and only the skins go in: *This pack also bundles AI drivers — only the skins are installed; your career manages the drivers.*

## When the game quietly throws the grid away

Automobilista 2 attaches each driver to a car by the name of the livery. If that name does not match a livery actually installed, the game discards the entire entry for that car and puts one of its own drivers in it, with default skills. There is no error and no warning: the race runs, and all you notice is that the AI feels odd.

There are two causes and they need different fixes.

| What happened | What to do |
|---|---|
| A livery pack renamed the liveries the grid points at | Remove or disable the pack, then launch from the app again and restart Automobilista 2 |
| The track runs a different aero kit, so the class has another name | The grid is written for every aero variant we know of; if it still happens, report the class name so the variant can be added |

The second one is why low-downforce circuits like Monza and Le Mans, and the ovals, used to run a generic field: the car changes bodywork kit, the game looks the grid up under that other name, and finding nothing it falls back to its own drivers.

The mod checks the real grid against what it wrote, on track, every race. It needs at least four cars it can judge — yours and the safety car do not count — and it only complains when fewer than half of them are ours, so a short grid or one stray generic will not scare you. When it does complain it writes which of the two causes it is, the names of the intruding drivers and the fix, into the support log. **Settings** → **Support** → **Activity log** has the **View log** button, which opens the logs folder.

## If something looks wrong

- **"The same driver is on the grid twice"** - on a career class each person appears once, and on a multiclass weekend someone already racing in a faster class is left out of the slower one. Standings score a driver once per round, their best result, however many times a grid lists them. A class the career never runs has no championship field behind it: its grid repeats a short cast across the liveries and adds a number to keep the names unique, which is where a duplicate with a number after it comes from.
- **"The names in the race are not the ones the app shows"** - the game is racing the grid it read when it started. Restart Automobilista 2 from the app. If the names on track are the game's own drivers rather than ours, the grid was thrown away: see the table above.
- **"A rival appears as a code instead of a name"** - it is a driver the world invented to fill a seat that a retirement left open, so it turns up from your second season on. Their name failed to build. Report it with the season and the series.
- **"The app announced one grid and another one turned up"** - check, in this order: whether the game has been restarted since your last signing, whether **Most cars on track** was changed since the last launch, and whether the class is one where the game replaced our drivers with its own.
- **"Aggression is on Low and they still dive-bomb me"** - **Low** re-maps how hard the field attacks; it does not switch attacking off, and no rival is written passive. Mistakes are a separate dial, and they are highest in the lower categories on purpose. To use your own numbers instead, set the **AI difficulty** row of **Settings** → **Race setup** → **Auto or Inherited** to **Inherited**.
- **"Every rival attacks the same way"** - **AI aggression** is on **High** or **Max**. The game flattens the per-driver character above **Medium**.
- **"Restore originals will not run"** - Automobilista 2 has to be fully closed, and the button asks twice. If it says the game is running when you think it is not, close it from Steam and try again.
- **"I restored my files and the mod's grids came back"** - pressing **Play** writes them again. That is the restore working as designed; uninstalling is what removes them permanently.
- **"AI cars stop on track with no fuel"** - two things do this. A refuelling ban binds the AI as well, and it should only exist in series where the real rules forbade refuelling; anywhere else, report the series. Otherwise check **Fuel Usage** in Automobilista 2's own **Options** → **Gameplay**: a high multiplier left over from another session empties every tank, yours included.
- **"The whole field pits on the same lap"** - it should not. Fuel target and the switch to wets are per driver. Report the class.

## See also

- [[Difficulty-And-Adaptive-AI]]
- [[The-Living-World]]
- [[Paddock]]
- [[Times]]
- [[Skins-And-Liveries]]
- [[DLC-And-Missing-Content]]
- [[Weather-And-Race-Format]]
- [[Settings]]
- [[Updating-And-Uninstalling]]
- [[Troubleshooting]]
- [[Glossary]]

---

**English** · [Español](ES-Rivals-And-Grids) · [Português](PT-Rivals-And-Grids) · [Italiano](IT-Rivals-And-Grids) · [Deutsch](DE-Rivals-And-Grids) · [Français](FR-Rivals-And-Grids) · [Русский](RU-Rivals-And-Grids) · [한국어](KO-Rivals-And-Grids)

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._

_This wiki is regenerated from the app itself; edits made here are overwritten._
