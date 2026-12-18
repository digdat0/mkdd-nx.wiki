**Online party** is MKDD-NX's own multiplayer mode. One console hosts a lobby, the others join it, and everyone races together: Race, Trick Style or Battle, with up to 8 karts, split screen included. It is separate from the game's [[LAN mode|LAN-Play]]: the two use different ports and never meet. Switches and PCs play together.

Today it plays **on one network** (the same router, or a host's address you type in). Nothing is sent over the internet and no server is involved.

## What you need

- Two or more consoles or PCs running MKDD-NX, all the **same version**.
- All on the **same network**. A wired or 5 GHz Wi-Fi link works best.
- **LAN play set to ON** on every console (the − menu's **Multiplayer** page, then **Restart now**). Online party uses the same switch.
- The **standard game on every console: Mods > Level pack set to none**. Online party does not run with a mod pack (Plus, Retro Track Grand Prix).
- The **same custom tracks, characters and karts** on every console. The lobby compares them and turns a console away with a different set. To play on the same courses, copy the same `mods/` folders to each console.
- **Custom items are off** during online play, so every console sees the same race.

## Start a party

1. On the title screen, open the game's network entry. A page with two choices comes up: **LAN MODE** (the game's own) and **PLAY TOGETHER ON THIS NETWORK** (online party).
2. Choose **Play together on this network**.
3. **One console hosts**, the others join:
   - **Host:** open a lobby. The lobby page shows who is in.
   - **Join:** the console looks for lobbies on the network. Pick the host from the list. If nobody shows up, check that both are on the same network and the same version. On Windows, allow MKDD-NX through the firewall the first time it asks. You can also type the host's address under **LAN peer** on the LAN play page.
4. Every player **picks their drivers and kart** on the LAN selection screen, then **readies up**.
5. The host starts the race once everyone is ready (or without those who aren't, after a confirmation).

## The lobby

- **Up to 8 consoles**, and up to 4 players on each console (split screen). The game's limit is 8 karts in a race.
- **Two to a kart** (Double Dash's two riders) can be on or off; it is the host's choice.
- The **host picks the race**. The others see "THE HOST PICKS THE RACE" and get the host's settings.
- The host's rules (laps, cheats, special items and so on) count for **everyone** during the session.

## Modes

| Mode | What the host picks |
|---|---|
| **Race** | A cup, or a single race, with the engine class and number of laps. Cup standings carry over from race to race |
| **Trick Style** | One of the trick tracks (see [[Tricks]]) |
| **Battle** | An arena (Cookie Land, Nintendo GameCube, Block City, Pipe Plaza, Luigi's Mansion, Tilt-A-Kart) and the type: Balloon Battle, Shine Thief or Bob-omb Blast |

The host can also fill the field with **computer karts**. They are decided on the host and drive the same way on every console.

After a race everyone returns to the lobby.

## How it plays

Every console runs the whole race. A console sends only its own player's controller, and the others drive that kart from it, so the race stays small on the network. The host keeps the race clock. If a console's inputs arrive late, the others wait a moment rather than guess, so the karts never drift apart.

A console that falls behind causes a short stall for everyone. A good link matters more than a fast one.

## If something goes wrong

| Problem | Try |
|---|---|
| "LAN PLAY IS OFF IN OPTIONS" | Turn **LAN play** ON in the − menu's **Multiplayer** page, then restart |
| "NOT WITH A MOD PACK ON" | Set **Mods > Level pack** to none on this console, then restart |
| No lobby is found | Same network and same version on both. Allow MKDD-NX in the Windows firewall. Home mesh networks can block discovery between nodes: type the host's address in **LAN peer** |
| A console is turned away | Different version, or a different set of custom tracks, characters or karts |
| The race stutters for everyone | One console's link is poor. 5 GHz near the router, or a cable |

Logs: `logs/mkdd.log` lists the lobby and race steps with `online:` lines.
