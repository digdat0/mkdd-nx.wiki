The **MKDD-NX Characters** app turns custom character mods, downloaded for the MKDD Patcher, into characters MKDD-NX loads from the SD card. They show on extra pages of the character select screen. Your disc image and saves are never changed.

## Download

From the [latest release](https://github.com/digdat0/mkdd-nx/releases/latest):

| Computer | File |
|---|---|
| Windows | `MKDD-NX-Characters.exe` |
| Mac, Apple Silicon (M1 and later) | `MKDD-NX-Characters-arm64.dmg` |
| Mac, Intel | `MKDD-NX-Characters-x86_64.dmg` |

Nothing else needs installing.

- **Windows:** if it says "Windows protected your PC", click **More info**, then **Run anyway**.
- **Mac:** open the `.dmg` and drag the app to **Applications**. The app isn't signed by Apple, so the first time, right-click it and choose **Open**. On newer macOS, if that isn't offered, try to open it once, then go to **System Settings > Privacy & Security** and click **Open Anyway**.

## Get characters

- [Mario Kart: Double Dash!! on GameBanana](https://gamebanana.com/games/6555) (Skins and Characters)
- The MKDD wiki's [List of Custom Characters](https://mkdd.org/wiki/List_of_Custom_Characters/)

Download them and unzip them. Most come as a folder with a `modinfo.ini` and a `files` folder. You can keep many in one folder and add them all at once.

## Use the app

1. **Add mod or folder of mods…**: pick one character mod, or a folder holding many. On Windows you can also drop folders on the window. Each character in them is listed. A mod the game can't use is rejected, with the reason: no model, a broken model, a skeleton no character has, or one already in the list.
2. **Disc image** (optional): your own `.iso` or `.gcm`. Each model is then checked against the character it replaces: its skeleton and its textures. The disc is only read.
3. Click a character to check or change it:
   - **Name**: the name shown in the game.
   - **On**: the character it plays as. It takes that character's weight, stats, voice and special item.
   - **Cell**: where it shows on the select screen. **Automatic** lets the game place it.
   - **Author** and **Source link** are kept with the character, so its creator stays credited.
4. **Remove** takes one out of the list. **Check again** rechecks them all, after you pick a disc image for example.
5. **Output folder**: pick `switch/MKDD-NX/mods/characters/` on the SD card (create the folders if needed), or a folder on your computer to copy there later.
6. **Export…** writes one folder per character, each with a `character.ini`. If some have errors, it asks before writing them.

```
sdmc:/switch/MKDD-NX/mods/characters/
    shyguy/
        character.ini
        driver.bmd
        face.bti, map.bti, name.bti   (optional)
```

## In the game

- On the character select screen, **X** and **Y** turn the pages. Page 1 is the game's own 20.
- A cell with no character on that page is dimmed.
- Random picks from every page.
- Up to 128 characters.
- A missing map icon or name tag is made from the face and the name.
- A race never has the same character twice, so a custom character and the one it plays as can't race together.

## Without the app

Copy a pack's `files` folder (the one the MKDD Patcher uses) into `mods/characters/<pack name>/`. Every driver model in it becomes a character. To name them, put a `names.txt` next to `files` with one line per character, for example `nokonoko=SHY GUY`.

```
sdmc:/switch/MKDD-NX/mods/characters/
    Some Pack/
        files/MRAM.arc/mram/driver/nokonoko/driver.bmd ...
        names.txt      (optional)
```

## Command line

The app is `tools/charpack.py` in the repository (Python 3 with Pillow):

```
py -3 tools/charpack.py                                         the window
py -3 tools/charpack.py --cli --iso GAME.iso --out OUT MOD [MOD ...]   check and export
```

## Problems

| What you see | What to do |
|---|---|
| A mod is rejected | The reason is shown. Usually it has no driver model, or it isn't a character mod (a kart or a course). |
| **Status** says error | Click it for the details. Exporting it anyway may crash or show it wrongly. |
| The character moves oddly | Its model was made on another character's skeleton. It moves with that character's animations: set **On** to that character. |
| It doesn't show in the game | Check the folders are in `switch/MKDD-NX/mods/characters/`, one folder per character. |
