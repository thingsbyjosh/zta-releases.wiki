# Garage

The shelf: every car you own, in the paint you bought it in, where you can also sell them, plus the terms of the contract you are driving under.

## The header

**GARAGE**, and under it a count — **{n} owned · {m} classes**. Two cards of the same model in different paints count as two.

On the right sit two things. Your reputation tier, one of **Unknown**, **Prospect**, **Known**, **Established**, **Star** or **Legend**, with a coloured dot. And your balance as a pill, the same number the top bar carries on every screen.

Above all of it, in the corner of the app, is your name with the label **RATING** and a number. That is your Rating, not your reputation points, which are what the tier chip on this screen is drawn from. [[Glossary]] separates the two properly.

While the screen is fetching, it says **Loading…**. If it cannot load at all, or you own nothing yet, you get **You need a car in this class** — on an empty garage that message is just the app's way of saying the shelf is bare.

## A car card

Each card is a photo of that exact car in that exact paint, with the class name and its colour top left and a green **◈ OWNED** top right.

If you have a skin pack installed for that livery, the photo is the installed paint rather than the factory one. Where the app has no picture at all, the panel shows the class's short code instead of the car. Neither changes what you drive.

Under the photo: the car's name, then its year, its class and **◆ Collectible**. Then the spec sheet, the same figures the pre-race screen shows — **Power**, **Torque**, **Weight**, **Balance (f/r)** and **Layout**, read from the game's own vehicle data. A car with no data behind it gets three bars instead, **POWER**, **GRIP** and **BALANCE**.

Each card also shows its race distance, what it **Sells for** and a **Sell** button.

## How a car gets onto the shelf

Only by buying it. **BUY** on the pre-race screen is the single way in, and it works the same everywhere: a calendar round, a period round in **Memories**, a special event. Events are worth watching for it, because there every car is buyable whatever your contract says, and often at a discount while the event runs.

Two things that look like ownership are not:

- **Renting.** A rental lasts one race and leaves nothing behind.
- **A team car.** Under a contract the team lends you the machine. It never appears here; what appears is the **Car fixed by team** chip on the contract strip.

One car arrives free: a 1967 F1, the opening gift of [[Memories]].

Every car-and-paint pairing is a separate thing you own, so buying the same model in a second livery gives you a second card with the same name and a different photo. That is not a duplicate. It is also why a car you are certain you own can ask you to buy it again on the pre-race screen: the paint on screen there is not the one on your shelf. [[Skins-And-Liveries]] covers the pairing in full.

## Selling a car

Press **Sell** on a car card and confirm **Sell this car?**. A car brings back 40% of what you paid for it, less what the distance raced in it takes off, down to 20% at 10,000 km; a car that has not raced sells for the full 40%. Cars bought before 0.8.3 sell the old way, on the price when new.

The card tells you when it cannot be sold: it is entered in a race that has not been settled yet, it is the only car you have for an active contract, it was a gift, it has no resale value, or it is no longer in your garage.

Keeping a car costs nothing. Cars on the shelf are not billed, not taxed and not worn down by sitting. You pay for the one you race, on the race you race it.

## The active contract strip

Under the header, when you are under contract, sits a panel headed **Active contract** with the series name on the right and four cells:

| Cell | What it reads |
|---|---|
| **Duration** | **Season {n} / {m}** — which season of the deal you are in, out of the total. |
| **Money flow** | **+₡ {n}/race** if the seat pays, **Self-funded** if it does not. |
| **Role** | **Lead driver** or **Team driver**. |
| **Objective** | **Top {n}**, the finishing position the team expects this season — or **{x}/{y} met** on an older deal that counted objectives race by race. |

Below the cells, **Type** names the deal — one of **Self-funded**, **Pay-per-event**, **Co-pay**, **Covered / semi-pro**, **Paid pro**, **Factory / works** — and then the money is split in two lines. **Team covers** lists what the team pays for, out of **seat**, **consumables**, **repairs** and **travel**, or reads **everything**. **You pay** lists the rest, or reads **everything**. That pair is the honest summary of a contract: read it before a race rather than after.

Two chips can follow. **◈ Car fixed by team** means the machine is not your choice, and it names the car. **✉ Renewal on the table** means the team has already put an extension in your **Inbox** — go and read it, because it does not sign itself.

The strip shows one contract, the first of yours. If you hold several, **Paddock** → **My contracts** is the full list and the one to trust for what you are racing next. With no contract at all the strip is simply not drawn: you are a privateer, you pick your own car and paint from this shelf, and you pay for everything. [[Contracts]] goes through all six types.

A mail in **Inbox** warning you about your finances carries a **View garage** button, which lands you here.

## When a car is missing from the shelf

Before Automobilista 2 has run once alongside the app, the app knows nothing about your install and filters nothing, so everything shows. The first time it reads your install, anything it decides you cannot use drops out of the car lists — this shelf included, and the **{n} owned · {m} classes** count with it. The usual moment for that is the first time you connect, which is why it looks like connecting deleted a car.

It did not. Ownership lives in your career save and is not touched. Nothing is sold, refunded or forgotten, and when the content comes back the car is on the shelf again, in the same livery.

**Settings** → **Content & DLC** → **Manage** is the screen that says why. There are three answers: the pack reads **Not detected**, so the game is not listing that content; the row carries **Not in your Steam account**, so the files are on your disk but the purchase is not on your account; or you set that pack to **Off** yourself. [[DLC-And-Missing-Content]] works through all three.

The same filter applies on the pre-race screen, so a car missing here is missing from **YOUR GARAGE** there too. A car that is on this shelf but not in that list is a different matter: the pre-race list only shows cars of the class the round is run for.

## If something looks wrong

- **"A car vanished when I connected to AMS2"** - the app filtered against your install for the first time. The car is still in your save. **Settings** → **Content & DLC** → **Manage** names the pack and why it is out.
- **"Why can't I sell this car?"** - the card names the reason: an unsettled race, the only car for an active contract, or a gift.
- **"I have two cards for the same car"** - two paints of it. Each car-and-paint pairing is its own unit and gets its own card.
- **"The car my team gave me is not in the Garage"** - a team car is lent, not owned. The **◈ Car fixed by team** chip on the contract strip is where it shows up.
- **"The Car fixed by team chip does not name a car"** - the name is not kept when the app restarts, so the chip comes back bare. The car is still fixed, and the pre-race screen shows which one.
- **"There is no contract strip"** - you hold no contract. **Hub** confirms it: the **Contracts** tile reads **Privateer**.
- **"The strip shows a different series from the one I am racing"** - it only ever shows one deal, the first of yours. Read **Paddock** → **My contracts** for the rest.
- **"The card shows a dash instead of a class"** - the app has no display name for that class. The car, its photo and its specs are unaffected.
- **"It says You need a car in this class and I own cars"** - that message doubles as the empty state. If it appears with cars you know you own, they were filtered out by the content check above.
- **"The photo is not the paint I bought"** - when the app has no picture for the exact paint it shows the same car in another livery. What goes on track is still the paint you own.
- **"Is a car on the shelf costing me anything?"** - no. A car is charged for on the races you take it to and nowhere else. If money is leaving between races, it is not coming from here — see [[Money]].

## See also

- [[Pre-Race]]
- [[Money]]
- [[Contracts]]
- [[Skins-And-Liveries]]
- [[Skins]]
- [[Memories]]
- [[DLC-And-Missing-Content]]
- [[Sponsor-Cards]]
- [[Paddock]]
- [[Glossary]]

---

**English** · [Español](ES-Garage) · [Português](PT-Garage) · [Italiano](IT-Garage) · [Deutsch](DE-Garage) · [Français](FR-Garage) · [Русский](RU-Garage) · [한국어](KO-Garage)

_Zero to Apex 0.8.3 - page reviewed 2026-12-22._

_This wiki is regenerated from the app itself; edits made here are overwritten._
