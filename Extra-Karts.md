Extra karts add more karts to the kart screen, next to the game's own. **GameCube kart mods need no conversion and no app:** copy them to the SD card. Mario Kart Wii karts do need converting first: see [[Wii Karts|Wii-Karts]].

## Install

1. Get a Double Dash kart mod in MKDD Patcher layout, for example from [GameBanana](https://gamebanana.com/games/6555) or the [MKDD wiki](https://mkdd.org/wiki/List_of_Custom_Characters/Vehicles#Vehicles), and unzip it.
2. Copy its folder to `sdmc:/switch/MKDD-NX/mods/karts/`, as it is:

   ```
   sdmc:/switch/MKDD-NX/mods/karts/
       Bolt Buggy/
           modinfo.ini
           files/MRAM.arc/mram/kart/noko_all/
               noko_k_body.bmd
               ...
   ```

3. Turn on **Mods > Extra Karts** in the − menu, then **Restart now**.
4. On the kart screen, press left or right: the extra kart sits next to the kart it is based on.

MKDD-NX finds any folder named after a kart (`wario_all`, `noko_all`, ...) that holds that kart's `<name>_k_body.bmd`, up to a few folders deep. A mod still in its `.zip` isn't read, so unzip it first. The name shown comes from `modinfo.ini`, else the mod's top folder.

## How they drive

An extra kart changes only the look. Its speed, acceleration, weight and class are those of the kart it is added next to, so a mod in `noko_all` drives like Koopa Troopa's kart.

Without **Cheats > No weight classes**, the kart screen offers only karts matching your drivers' weight class, so an extra kart on a heavy kart won't appear for two light drivers. The Parade Kart's are offered to everyone.

## Limits

- **128 extra karts.** Any more are skipped, and the log says `no room`.
- **Not in LAN play:** both consoles must agree on a kart's joints, so the stock karts are used.
- A part the mod doesn't include stays the stock kart's.
