# What Is Zero to Apex

Zero to Apex is a career mode for Automobilista 2: a separate app that runs beside the game, starts you with no contract and zero reputation, and makes you earn every step. The first screen of its setup wizard calls it *A living career layer for Automobilista 2*.

## What it adds, and what it leaves alone

AMS2 already has the cars, the tracks and the racing. What it does not have is a reason to enter one race rather than another. That is the part Zero to Apex adds:

- A calendar that only moves forward. **Race** lays the season out day by day under **Continuous clock · manage your schedule**, and once a date is behind you it stays behind you.
- Contracts. Teams offer you seats, you negotiate them, and you either meet the objective or you lose the drive.
- Money. Every race has an entry fee and a prize, and you can end a season poorer than you started it.
- A ladder of seven levels, from **Karting & Club** up to **Works**, and gates that decide which series will let you in.
- A paddock that moves on its own. The AI drivers hold contracts, change teams, retire and get promoted whether you are watching or not.

The driving is untouched. Every race is an ordinary AMS2 race, in your own game, with your wheel, your assists and your setup. The app writes the race into the game's Custom Race for you, gets out of the way, and reads the result back when you finish.

## A race weekend, start to finish

One race comes before all of this. On a new career **Race** has no calendar in it: the tab holds a single **Calibration race**, car and circuit already chosen, and one button, **Start calibration**. Run it and the calendar appears.

1. Open **Race**. Rounds are grouped by day. Each card carries the class, the circuit, the length, the grid size and a gold **PRIZE** chip; a locked one says what it needs, in words like **Requires superlicense** or **Requires DLC**. Press **ENTER →**.
2. The pre-race screen prices the weekend. **RACE LENGTH** lets you cut the distance, the cost panel shows the **estimated total race cost**, and you pick the car: one from **YOUR GARAGE**, or one **AVAILABLE FOR THIS EVENT** that you **BUY** or **RENT**. **RACE THIS CAR** starts it.
3. The app writes the race into AMS2's Custom Race, steps aside on its own and tells you **Switch to Automobilista 2 to drive. Your result appears here once the race settles.**
4. Drive it in AMS2, all the way to the end.
5. When the mod has scored it the app says **Race scored**: *Your result is in. Exit the race in Automobilista 2 to get back to the main menu, and it opens here.* Crossing the line is not enough — the result screen waits until you are back at AMS2's own main menu.
6. **Results** opens: your finishing position, the money broken down line by line, and the **ELO**, **REP** and **EXP** cards that say what the race did to your career.

A day can hold more than one round, and when it does the calendar prints **One race per day** on it: entering one turns the other into a DNF. Everything else — repairs, sponsor payouts, the standings, whether a team is still happy with you — settles out of that result without you doing anything.

## Two programs, one career

The app does not replace AMS2 and does not run without it. Press **Play** and it launches the game through Steam and links to it. It cannot link to a game that is already open: in that case the button reads **Restart AMS2** instead, and pressing it explains why — *Windows only reads the overlay file when the game starts, so it has to be restarted. Any race in progress will be lost.* — and turns into **Yes, close and restart**. So start AMS2 from the app, not from Steam.

Two things in AMS2 have to be right, and the app checks both. The game must run in borderless, because the app covers the game window while you are managing your career. And **Shared Memory** must be set to **Project CARS 2** in the game's own options — without it, in the words of the warning, *the mod can't read results or settle your races*.

The first time you open it, a five-step wizard picks your language, finds your installation and your game user folder, checks the display mode, offers to build the car photos and track maps out of your own copy of the game, and ends on **Your career**. The images are the slow step, and it is the one you can skip: the app runs on placeholders until you generate them, and **Settings** → **Game assets** does it later with **Regenerate**.

To put your rivals on track, the mod writes its own AI grids into your AMS2 user folder, backing up any file you already had there. **Settings** → **Game files** has a **Restore originals** button that puts yours back and removes the mod's — close AMS2 first, because the game holds those files open while it runs. AMS2 reads the grids only when it starts, so when drivers change seats the app puts up a banner and a **Restart AMS2 now** button.

Your career is not stored inside your AMS2 save. It lives in its own folder, `%LOCALAPPDATA%\ZeroToApex`, which is why updating the game does not put your progress at risk. You can keep several careers side by side: **Settings** → **Profiles** holds one save per profile, in **Career** mode or in **Sandbox**, which the app describes as *everything unlocked from the start plus 10,000,000 CR. No calibration race.*

## The app, tab by tab

Thirteen tabs run across the top of the window, in this order.

| Tab | What it is for |
|---|---|
| [[Hub]] | Your career at a glance: contracts, credits, rating, what is coming up. |
| [[Race]] | The master calendar. This is where races start. |
| [[Tree]] | The whole ladder as one grid, discipline by discipline, with what each locked series requires. |
| [[Championships]] | The seasons you are enrolled in, the ones you could join, and the standings. |
| [[Times]] | Every race you have run, with the full grid and lap times. |
| [[Paddock]] | Offers, who drives where and until when, and what you are signed to. Three sub-tabs: **OPPORTUNITIES**, **THE PADDOCK**, **MY CONTRACTS**. |
| [[Sponsors]] | Your sponsor cards: the ones paying out and the ones on the bench. |
| [[Memories]] | Historic eras. You get into one when you own a car from it. |
| [[Profile]] | Your full record: rating band, world rank, career arc, superlicenses. |
| [[Inbox]] | Mail from Atenea, your manager, plus offers, renewals and press interviews. |
| [[Garage]] | The cars you own. A team seat lends you a car; owning one lets you enter on your own. |
| [[Skins]] | Liveries for your cars, and packs you can install into the game. |
| [[Settings]] | Difficulty, app preferences, profiles, game files and assets, your account and the support log. |

There is no Market tab. The driver market lives inside **Paddock**, on its first sub-tab, **OPPORTUNITIES** — that is where offers arrive and where the rest of the app sends you when it says to go and look at them. [[Market]] covers it.

Some screens are not tabs and only turn up when the moment arrives: [[Pre-Race]] before you go out, [[Negotiation]] when you answer an offer, [[Tryouts]] when a team wants to see you drive first, [[Card-Shop]] after a podium, and [[Season-Rollover]] at the end of December.

## Rating and reputation, and one label that lies

The career runs on two separate numbers, and this is where most new players get stuck.

Your **Rating** is your sporting level. It starts at 1250, it is always four digits, and it moves with who you finish ahead of. Your **Reputation** is how well known you are, counted in points. It starts at 0, stays small for a long time, and moves with where you finish and what you say to the press.

The top right corner of the app, under your name, shows the label **REP** followed by a four-digit number. **That number is your Rating, not your reputation points.** The label is in the wrong place and it will be corrected. Until then, read that corner as your Rating; your reputation points are the small figure in **Paddock** → **OPPORTUNITIES**, under the heading **REPUTATION**. [[Glossary]] sets both scales side by side, along with **XP**, which is a third number again and the only one that raises your career level.

## What it does not do

It does not drive for you and it does not decide your race. Every result it settles is one you produced in AMS2.

It does not hand you content you do not own. A round whose cars need a pack you have not bought is locked and says **Requires DLC**, with the pack named beside it. A round whose *circuit* belongs to a pack you do not own is not locked: it moves to a circuit you do have and carries a **swapped** badge, and hovering the badge says which circuit it would have run on and which pack that one belongs to. **Settings** → **Content & DLC** lists what it found in your install.

It does not touch the game's own cars, tracks or physics. What it adds to your AMS2 folders is its own AI grids, plus the display setting if you asked it to fix that for you — and it keeps a backup of both. **Restore originals** hands the grids back.

## If something looks wrong

- **"The corner says REP but that number looks like my ELO"** - it is your Rating. The label is wrong and it will be corrected. Your reputation points are in **Paddock** → **OPPORTUNITIES**, under **REPUTATION**.
- **"I crossed the line and the app is still waiting"** - if it says **Race scored**, quit the session in AMS2 and go back to the game's main menu: the result screen opens there. If it never scores anything, check **Shared Memory** in AMS2's options. It has to say **Project CARS 2**, and the game needs a restart after you change it.
- **"I started AMS2 from Steam and the app will not link to it"** - it cannot link to a game that was already running. The button turns into **Restart AMS2**; press it twice and it closes AMS2 and starts it again for you. Next time, press **Play** in the app first.
- **"The drivers on track are not the ones the app listed"** - AMS2 reads the grids only when it starts. Restart the game; the app puts up a banner with a **Restart AMS2 now** button when that is the reason.
- **"The app says my AMS2 version is not supported"** - a game update has landed ahead of a mod update. Check for a mod update instead of forcing it: running on an unvalidated build can crash the game.
- **"I keep winning races I never drove"** - **Race simulation (debug)** in **Settings** is on, and a **SIM** chip sits in the top bar while it is. It fabricates a result in a few seconds so career progress can be tested, and it skips the driving entirely.
- **"A round says it runs somewhere else and I think it is locked"** - a **swapped** badge is not a lock. The round runs, on a circuit you own, because the one on the calendar belongs to a pack you do not have. A locked round says **Requires DLC** instead.
- **"The app is covering my game window"** - that is management mode, and it is why AMS2 has to run in borderless. It steps aside on its own when a race launches.

## See also

- [[Requirements-And-Compatibility]]
- [[Installing]]
- [[Linking-With-AMS2]]
- [[Required-AMS2-Settings]]
- [[Creating-Your-Driver]]
- [[The-Calibration-Race]]
- [[Your-First-Race-Start-To-Finish]]
- [[Glossary]]
- [[The-Ladder-And-Series-Access]]
- [[Where-Your-Save-Lives]]
- [[Known-Limitations]]

---

**English** · [Español](ES-What-Is-Zero-To-Apex) · [Português](PT-What-Is-Zero-To-Apex) · [Italiano](IT-What-Is-Zero-To-Apex) · [Deutsch](DE-What-Is-Zero-To-Apex) · [Français](FR-What-Is-Zero-To-Apex) · [Русский](RU-What-Is-Zero-To-Apex) · [한국어](KO-What-Is-Zero-To-Apex)

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._

_This wiki is regenerated from the app itself; edits made here are overwritten._
