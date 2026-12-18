**Custom items** add 27 new items to the standard game: new shells, mushrooms and traps that appear in the item roulette next to the game's own. They are played in Grand Prix, Versus, Single Race and Custom Cup.

Like the other mods here, the items are **not included**. You make them on your own computer from the authors' downloads, and drop the result in your `mods/items/` folder.

Custom items work in the **standard game** only. They are off in [[LAN play|LAN-Play]], in [[Online party|Online-Party]] and with a level pack (Plus, Retro Track Grand Prix), because the other consoles would know nothing of them.

## Add items

1. Download the item mods you want from their authors (Double Dash item mods, and the Mario Kart Wii mod **Item Fever**).
2. Open **MKDD-NX Tools** (see the [[Characters app|Characters-App]] for where to get it) and go to the **Items** page. Drag the downloads onto it. It finds the mods by their files and writes one folder per item.
3. Copy the result into `mods/items/`:
   - **Switch:** `switch/MKDD-NX/mods/items/` on the SD card.
   - **Windows and Linux:** `mods/items/` in the app's folder.
4. **Start the game again.** Items are found at start-up.

An item whose folder is missing is just not in the roulette. You can add them a few at a time.

## Turn items on and off

In the − menu, open **Mods**, then **Items**:

- **Items** (left / right) picks the roulette: **STOCK** (the game's items only), **STOCK + CUSTOM** (the default) or **CUSTOM ONLY**. It needs no restart.
- Press **A** on the next row to open **Choose items**: a grid of the items you have. Press **A** on a tile to turn that item on or off, or **ALL** to turn them all on or off.

**NONE FOUND** means `mods/items/` has no usable items.

## The items

Each custom item takes over some of the rolls of one of the game's items, so they turn up alongside the game's own.

### Shells and bananas

| Item | What it does |
|---|---|
| **Black Shell** | A green shell that explodes at the first wall it hits |
| **Explosive Shell** | A red shell that explodes where it hits |
| **Purple Shell** | A red shell that also shrinks whoever it hits |
| **Snowball** | A shell that freezes the kart it hits for two seconds |
| **Boonana** | A banana that steals the item of whoever slips on it |
| **DK Barrel** | A banana that explodes |
| **Homing Bill** | The blue shell, drawn as a Bullet Bill |
| **Pac-Man** | The Chain Chomp, drawn as Pac-Man |

### Mushrooms and forms

| Item | What it does |
|---|---|
| **Rainbow Mushroom** | A golden mushroom whose first boost also makes you a star |
| **Mega Mushroom** | Boost, then 8 seconds big: items pass through you and karts you touch spin out |
| **Giga Mushroom** | A bigger Mega Mushroom |
| **Mini Mushroom** | A small kart: items miss you and nobody runs you over |
| **Boo Mushroom** | A boost, and the Boo's ghost for a while |
| **Life Mushroom** | A boost. The next time you spin out within 20 seconds, you get a star instead |
| **Rock Mushroom** | Six seconds as a boulder with repeating boosts. You keep the wheel |
| **Metal Box** | Ten seconds as a heavy metal box. You keep the wheel |
| **Bullet Bill** | Five seconds as a Bullet Bill that steers itself along the course, boosting and spinning out whatever it touches |
| **Banzai Bill** | Seven seconds as a bigger Bullet Bill |
| **Feather** | A big jump with a boost on landing |
| **Penguin Suit** | Three seconds of a penguin: faster across sand, grass and water |
| **Pull Star** | Two seconds as a star that steers itself along the course with repeating boosts |

### Attacks and tricks

| Item | What it does |
|---|---|
| **Boo** | Steals the item of the nearest kart ahead and gives you a roll of it |
| **Thunder Cloud** | A boost, then six seconds later it strikes its user with lightning |
| **POW Block** | A second after use, every kart ahead of you spins out |
| **Blooper** | Inks every kart ahead: a player's screen is covered for 7 seconds. Computer karts lose control for a moment |
| **Magic Wand** | The wand flies ahead of your kart, and the items of the karts in front of it turn into bananas |
| **? Block** | Gives each of your two drivers an item of the game's |

## Good to know

- You can hold one custom item at a time, as with the game's items.
- A used item's object is let go of the hand when its effect ends, so the next roll is a normal one.
- If a model doesn't load, the log says so (`items:` lines in `logs/mkdd.log`) and that item is left out of the race.

Credits: the items are the work of their mod authors. Item Fever is a Mario Kart Wii mod.
