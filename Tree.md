# The Tree

The map of the car categories your career runs on, filed by discipline and by the level each one sits at. It is a map, not a menu: nothing on it can be clicked.

## Reading the grid

Rows are disciplines, always in the same order: **Single-seater**, **Touring**, **GT**, **Endurance**, **Entry**, **Offroad**. The same names and the same colours as the **Discipline** filter in **Race**. **Entry** — karts, Caterhams, the one-make cups you start in — is the fifth row down, not the first, so look for it near the bottom.

Columns are the seven levels of a career, **L1** to **L7**: **Karting & Club**, **Grassroots**, **Regional**, **National**, **International**, **Professional**, **Works**. Your own level is picked out in the accent colour in the column header, and every column past it is faded.

Cells can be empty. **Endurance** starts at **L3** and has nothing before it. **Entry** stops at **L6** and **Offroad** at **L5**, so the right-hand end of those two rows is bare.

Each card is one category. It carries the category name and a purple **DLC** tag when that category is paid content. Some cards also carry a small number on the right, the count of cars in that category. That count comes from the game catalog the app builds when AMS2 runs, so on a fresh install no card shows a number. It is display-only either way.

## Your level, and the bar above the grid

The bar reads **Ladder progress** on the left and, on the right, **Unlocked to L3 · Regional · Next L4** — your level with its name, and the one after it. At **L7** the **Next** half is gone, because there is nothing above it. Underneath, seven segments fill up to where you are.

Your level rises with XP and nothing lowers it. Racing at or above your own level pays the XP that moves it; farming a category well below you barely does. The Tree only draws the result — there is no control on this screen that changes anything.

Dimmed cards are the whole meaning of "locked" here: their level is above yours. A card carries no other requirement, and no card tells you what it wants.

## Unlocked is not the same as enterable

A bright, unlocked card is not a promise that you can go and race it. **Race** is where the real gates show up. Three of them can stop a category your level has already opened:

- **By invitation**, greyed out and unclickable. Hovering it says *Closed grid — teams hire from the Market. Sign a contract to race here.* Renting or buying the car yourself does not get you in, and **NEXT AVAILABLE** will never land you on one of those rounds until you hold a contract in that championship.
- **Requires superlicense**. The championship needs a permit you have not earned. That badge is clickable and jumps you to the **SUPERLICENSE TEST** that opens it.
- **Requires DLC**, with the name of the pack after it. You do not own the content the round runs on.

Heritage categories work the other way round. A pre-2000 championship ignores your level entirely and asks you to own one of its cars instead — [[Memories]] is where you buy in.

The DLC gate is worth separating from the tag on the card. The **DLC** tag on a Tree card means *this category is paid content*. It never checks whether you own it, so it stays on the card either way. To find out what you actually have, open **Settings** → **Content & DLC** → **Manage**: every pack is listed as **Detected** or **Not detected**.

## Why Race and the Tree disagree about disciplines

Because they are labelling two different things.

A card on the Tree is a **car category** — the game's own grouping of cars. A row in **Race** is a **championship** — a name, a calendar, a rulebook and a grid that the mod builds on top of one of those categories. One category can carry several championships, and the discipline is decided separately on each side: per category on the Tree, per championship in **Race**.

Most of them agree. These are the ones that do not:

| Card on the Tree | Its row here | The championships it runs | Their discipline in **Race** |
|---|---|---|---|
| **Copa Truck** | GT | **Copa Truck Brasil**, **British Truck Championship**, **FIA European Truck (ETRC)** | Touring |
| **GTE** | GT | **WEC LMGTE Pro** | Endurance |
| **Sprint Race** | Offroad | **Sprint Race Brasil** | Touring |
| **Garage 56 Le Mans 2023** | Endurance | **Garage 56 Le Mans 2023** | Touring |
| **Copa Uno** | Entry | **Copa Uno**, **Copa Uno LATAM**, **Copa Uno Europa** | Touring |

The practical consequence is in the **Discipline** filter on **Race**: tick **GT** and the truck rounds are not there, because **Race** files them under **Touring**. When the two disagree, **Race** is the one that decides what you can enter and how it is filtered. The Tree row is a filing decision about the car, and it changes nothing else.

The names differ for the same reason. A card says **Stock USA Gen 3**; **Race** and **Championships** call the same cars **NASCAR NextGen**. A card says **Formula Hybrid Gen 2**; the championship is **F1 2019 (Hybrid Gen2)**. If a championship you race is nowhere on the Tree, look for the car rather than the title.

## The two badges in the corner

**LEGACY**, with the line *Relive your bloodline*, is a placeholder. There is nothing behind it and it does not respond to clicks.

Beside it sits a badge labelled **RATING TIER**, with a coloured dot and one of six names: **Unknown**, **Prospect**, **Known**, **Established**, **Star**, **Legend**. Those six names are the reputation tiers — the same ones as the ★ chip on **Hub** and the big tier name in **Market**. So the badge tracks your reputation points, whatever the label says.

The top bar carries the mirror image of the same mistake. Under your name the app prints **REP** and a four-digit number, and **that number is your Rating, not your reputation points**. Rating is your sporting level and starts at 1250; reputation is public standing, counted in points, and starts at 0. They move for different reasons and they are not interchangeable. Both labels sit on the wrong number, and the **REP** one will be corrected. Until then, read the corner as your Rating and this badge as your reputation tier. [[Glossary]] pulls the two numbers apart in full.

## If something looks wrong

- **"Race says this series is Touring and the Tree filed it under GT"** - that is the categories-versus-championships split above. **Race** decides what you enter and how the **Discipline** filter behaves; the Tree row does not.
- **"A card is greyed out and nothing tells me why"** - it sits at a level above yours. That is the only thing that dims a card here. Check the bar for **Unlocked to L{n}** and raise it with XP.
- **"A card is bright but Race will not let me start it"** - read the badge on the round: **By invitation** needs a contract signed with a team, **Requires superlicense** needs the permit, **Requires DLC** needs the pack.
- **"The tutorial balloon says locked ones show what they require"** - they do not. A dimmed card carries no requirement text, and the requirement is always the same one, your level.
- **"The tutorial balloon over the bar says superlicences unlock the next step"** - they do not. A superlicense opens one championship, not a level. XP is the only thing that moves your level.
- **"I cannot find the championship I race anywhere on the grid"** - cards are named after the car category, not the championship. Find the car.
- **"The cards show no car numbers"** - the app has no game catalog yet. Launch AMS2 once with the mod attached. Nothing on this screen depends on that number.
- **"Clicking a card does nothing"** - correct, it is not a link. Enter races from **Race**, and read a championship's calendar, rules and points in **Championships**.
- **"The last columns are cut off at the right"** - the grid has a minimum width. Scroll it sideways, or hold Ctrl and press the minus key to shrink the app until L7 fits. Ctrl and 0 puts the scale back to 100%.
- **"No ladder data yet."** - the screen has no career to read. Load or create a driver profile and come back.

## See also

- [[The-Ladder-And-Series-Access]]
- [[Race]]
- [[Championships]]
- [[Superlicenses]]
- [[DLC-And-Missing-Content]]
- [[Memories]]
- [[Glossary]]

---

**English** · [Español](ES-Tree) · [Português](PT-Tree) · [Italiano](IT-Tree) · [Deutsch](DE-Tree) · [Français](FR-Tree) · [Русский](RU-Tree) · [한국어](KO-Tree)

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._

_This wiki is regenerated from the app itself; edits made here are overwritten._
