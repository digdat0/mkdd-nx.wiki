Press **−** at any time in the game for the options menu (or hold it, with **Controls > Open menu** set to a hold). Every option below is saved to `config/settings.ini` in the app folder.

## Main page

The game pauses while the menu is open (and while the Switch is in the HOME menu or asleep). It
also opens by itself when a controller in use disconnects; reconnect it and close the menu.

| Option | |
|---|---|
| Game | the page below |
| Graphics | the page below |
| Camera | the page below |
| Controls | **Button mapping** (each Switch button's GameCube button or action: Driver FPV, Kart FPV, jump, camera reset; A, B, R, X and Start always keep a button, the rest may have none), **Joy-Con sideways** (the same for a single Joy-Con held sideways) **Sync controllers** (the system screen for pairing, the player order and single Joy-Cons) and **Open menu** (Press (default), Hold 3 sec or Hold 5 sec: − opens the menu only once held that long, so a stray press doesn't pause a race; the menu that opens by itself when a controller disconnects then only closes, with − or B). See [[Controls]] |
| Multiplayer | the page below |
| Mods | **Level pack**: which installed mod to play, PLUS, RTGP, RTGPBABY or RTGPCLASSIC, or OFF for the standard game (NONE FOUND when no mod is installed; see [Mods](https://github.com/digdat0/mkdd-nx#mods)). **Language**: ENGLISH, or FRENCH, GERMAN, ITALIAN or SPANISH when their files are in `mods/lang` (standard game only, after a restart; see [[Languages]]). **Stereo Music** (Plus only, see [[Stereo music|Stereo-Music]]). **HD textures** (Off (default) / On when `mods/hd/hd-textures.bin` is in the app folder (see [Mods](https://github.com/digdat0/mkdd-nx#mods)), else NO PACK), **Extra Karts** (see [[Extra karts|Extra-Karts]]), **Single player battle mode** (under **Game**: On (default) / Off: computer karts fill battles up to 4 karts; with one player, Battle is on the mode page), **Battle karts** (4 to 8, the karts in a single player battle; the computer karts can be any character, unlocked or not), **Bob-omb hits to win** (4, the game's own, to 20, in a single player Bob-omb Blast: the score still shows 4 stars, each lighting after its share of the hits, and being hit takes one hit off) and **Restart now**, which starts the game again to apply a Level pack or Language change (unsaved race progress is lost) |
| Cheats | the page below |
| Exit game | back to the homebrew menu. **Update** and **Debug** sit on the same row: press right |
| Update | shows this version and the latest release; **Check for updates** downloads and installs the newest `MKDD-NX.nro`, then **Restart now** starts it (save your progress first). The button reads UPDATE: NEW when there is one |
| Debug | the page below |

## Multiplayer

**Players 2 to 4** pressing − get their own small menu: **Camera** (their view, height, distance and free camera; the field of view, Race HUD and HUD assets stay player 1's), **Button mapping** and **Joy-Con sideways** for their own controller. Until a player changes something there, they use player 1's settings. Everything else in the menu is player 1's.

| Option | |
|---|---|
| Split screen | two players: **Top and bottom** (default, the game's) or **Side by side**, the screens left and right with a HUD laid out for them. Can be changed during a race |
| Full detail | **Off** (default) / **On**: with 2 to 4 players, load the single player version of each course and its single player objects (the game uses simpler ones in split screen). Costs frame rate. From the next course selection; never in LAN play |
| LAN play | **ON** / **OFF** (default): LAN play over Wi-Fi with other Switches, from the next start. **A** opens its page: **LAN play**, **LAN peer** (ANY, or the other console's address for networks that block broadcasts; this console's address is in the hint), **Connection** (consoles found, round trip, lost packets) and **Restart now** while a change waits for it. See [[LAN Play|LAN-Play]] |

In LAN play the menu doesn't pause the game, and from the first Wi-Fi mode screen the cheats, laps and any kart stay off until the app restarts.

## Graphics

| Option | |
|---|---|
| Widescreen | 16:9 (default): wider game camera, race HUD at the screen edges, menus 4:3 in the middle; or 4:3. On Windows and Linux also 21:9 and 32:9 |
| 4:3 edge border | Off / On: checkered border art in the side bars during races in 4:3 (menus keep black bars) |
| Docked resolution | on the TV (1080p output): Native (640x480), 1.5X, 2X (1280x960), 3X, 4X or Auto (default: 2X, stepping down when the frame rate drops). 4X holds about 60 fps with one player at stock clocks; 2 to 4 players run slower; handheld uses Handheld resolution. Windows and Linux also have 5X, 6X and 8X |
| Handheld resolution | on the Switch screen (1280x720): Native (the game's own 640x480), 1.25X, 1.5X (960x720, as many lines as the screen), 2X, 3X (about 50 to 60 fps at stock clocks, depending on the course) or Auto (default: 1.5X, stepping down when the frame rate drops) |
| Anti-aliasing | Windows and Linux, with the resolution on Auto: Off, 2x or 4x supersampling (smoother edges; needs a fast graphics card) |
| Sharpen | Windows and Linux: Off, Low, Medium or High |
| Texture filtering | Normal / 2x / 4x / 8x / 16x anisotropic filtering: sharper roads and walls at a distance (most visible with HD textures, which have mipmaps) |
| Color | Accurate / Vivid / Custom brightness, contrast, saturation (hold Y on that page to preview); saved to `config/color.ini` |

## Camera

| Option | |
|---|---|
| Camera view | Normal (the game's chase camera), Driver FPV (first person from the driver's eyes) or Kart FPV (first person with the kart's front in view), in 1 to 4 player races. Driver FPV follows the driver's head; each of the 21 karts has its own Kart FPV view. With either chosen, A opens its page: eye height, eye forward, tilt and defaults, added to the view. Kart FPV's are saved for each kart, chosen on the page's Kart line. Also in settings.ini (`driver_eye_up`, `driver_eye_forward`, `driver_tilt`, and `kart_add_up`, `kart_add_forward`, `kart_add_tilt` or, for one kart, `kart_add_N=up,forward,tilt`). Player 1's setting: changing it changes every player's view; then each player's right stick click switches their own camera between Normal and Kart FPV (Driver FPV can get a button too, in Button mapping). Y looks behind you in any view |
| Camera height | Low / Medium / Regular (default, the game's) / High: the chase camera's height; it never goes below the kart |
| Camera distance | Very close / Close / Regular (default, the game's) / Far / Very far: how far the chase camera sits behind the kart |
| Field of view | Normal / Wide / Wider / Widest / Wideee race camera, kept separately for 4:3 (default Normal) and 16:9 (default Wider); the row changes the current display mode's |
| Free camera | the right stick (a GameCube pad's C-stick) turns the camera around the kart. When you let go: Snap back (default), Ease back (glides back in about a third of a second) or Stay (until **Camera reset**, a button you choose in Button mapping). Off turns it off. Not on a single sideways Joy-Con |
| Race HUD | Classic (the game's), Modern (smaller pieces in the screen corners, 1 to 4 players) or Dashboard (one player: a bar along the top with position, items, laps, race time and a speed dial, the map and race order at the edges, and a rear-view mirror in the top left; with 2 to 4 players it is Modern). The mirror shows with the race HUD only, from the countdown, in every camera view |
| HUD assets | turn each part of the race HUD on or off (position, items, laps, map, speedometer, race order, race timer, Dashboard's rear-view mirror and the coin counter; left/right turns them all on or off), 1 to 4 players |

## Game

| Option | |
|---|---|
| Speed | the speedometer in MPH or KMH |
| Jump height | Off / Low / Mid (default) / High: a hop on the Jump button that keeps your speed and follows the slope. Jump has no button by default: give it one in Controls > Button mapping |
| Tricks | Off (default) / On / On + Wipeouts: hold the D-pad (or flick the stick) in the air to flip and spin, double-tap for specials, rider tricks and poses on Jump; landings are graded and a straight one boosts; On + Wipeouts spins you out on a bail and slows a sketchy landing. Off in LAN play. See [[Tricks]] |
| Drafting | Off (default) / On: line up right behind another kart at speed; wind streaks show the slipstream filling, and after about 1.25 seconds you get a short mushroom-style boost. Grand Prix and Versus only, off in LAN play. A opens its page: **CPU Drafting** (Off, Weaker or Same As You, the default), **Draft Strength** (Weak, Medium (default) or Strong: how long the boost lasts) and **Draft Distance** (Close, Regular (default) or Far: how far behind a kart a draft starts) |
| Coins | Off (default) / On: [[Coins]] on the race courses; each one held raises your top speed, hits and falls drop them. Grand Prix and Versus only (not Time Trial, battles or LAN play), from the next race |
| Rumble strength | Off / Low (default) / High; the game's own Rumble option must be on too |
| Versus CPUs | Off (default) / up to 4, 5, 6, 7 or 8 karts: a 2 to 4 player Versus race filled with computer karts, from the next race; off in LAN play |

## Cheats

| Option | |
|---|---|
| Unlock all | every character, kart, cup and mode while it is on; never written to your save, so your own progress stays as it is |
| No weight classes | any unlocked kart for any pair of drivers, whatever their weight |
| Special items | Normal, Any (any character can get any special item), or Custom (choose each character's) |
| Mini-turbo sweeps | how many steering sweeps charge a mini-turbo: 3 (the game's), 2 or 1 |
| Mini-turbo speed | up to +100% boost speed (the speed cap rises with it while boosting) |
| Mini-turbo length | up to 4x as long a boost |
| Mini-turbo for CPUs | the computer's karts get the three mini-turbo settings above too (off: only the players') |
| Perfect starts | every player gets the start boost at GO, without timing the button (holding it through the countdown no longer burns out) |
| Laps | Normal (the course's) or 1 to 7 laps, for Grand Prix and Versus races from the next race; Time Trial and Battle keep theirs |

## Debug

| Option | |
|---|---|
| Show FPS | Off / FPS / FPS + times: ms per game frame of the game thread (GAME), the graphics thread (GX) and the render thread (RENDER); 16.7 is the 60 fps budget |
| Logging | debug logs on the SD card, for bug reports: GAME, GAME + AUDIO (sound problems), AUDIO, or GAME + BATTLE AI (also every decision of the battle CPUs) |
| Profiler | Off / On: a sampling profile (`logs/mkdd_prof.bin`) for performance reports, from the next start |
| GPU test | Off / On, from the next start: during races, switches between graphics settings and writes their GPU times to the log |
| Clocks | **System** (default): the game leaves CPU, GPU and memory clocks to the system or an overclock tool (Horizon-OC, sys-clk). **Game**: the game boosts the CPU while booting and raises handheld to CPU 1020, GPU 460, memory 1331 MHz (restored at exit). From the next start. With an overclock tool, keep System: the two would fight over the clocks (uneven frames, a crash when toggling the overclock while booting). For speed on stock clocks, set the resolutions to Auto |
