**Single Race** and **Custom Cup** on the mode page race on the game's 16 courses and on community-made ones. Custom tracks are not included: download them from their authors. Your disc image is never changed.

## Where to get tracks

- [GameBanana: Mario Kart: Double Dash!! mods](https://gamebanana.com/mods/games/6555)
- [The MKDD wiki](https://mkdd.org/)

Look for **custom race tracks** in the MKDD Patcher / MKDD Extender layout: a folder (usually zipped) with a `trackinfo.ini` and a `track.arc` in it. Not everything on those sites is one:

| Download | Works here? |
|---|---|
| A custom race track (`trackinfo.ini` + `track.arc`) | Yes |
| A track pack (many track folders) | Yes |
| A battle arena | No, it is skipped |
| A whole-game mod (`.xdelta`, `.iso` patch) | Not as a custom track. Retro Track Grand Prix is installed [[its own way\|Retro-Track-Grand-Prix]] |
| A character or kart mod | See [[Character packs\|Characters-App]] and [[Extra karts\|Extra-Karts]] |
| Mario Kart Wii tracks (`.szs`) | No |

## Add a track

1. **Unzip the download on a computer.** The app does not read `.zip`, `.7z` or `.rar` files. If the archive holds more archives, unzip those too.
2. Copy the unzipped folder into `mods/tracks/`:
   - **Switch:** `switch/MKDD-NX/mods/tracks/` on the SD card.
   - **Windows and Linux:** `mods/tracks/` in the app's folder, the one that holds `save/` and `config/`.

   Create `tracks` if it is not there.
3. **Start the game again.** Tracks are found at start-up.

Each track needs its own folder. Sub-folders are fine (a pack can stay as it unpacks):

```
mods/
  tracks/
    My First Track/
      trackinfo.ini        required
      track.arc            required
      track_mp.arc         3-4 player version
      lap_music_normal.ast the track's music
      lap_music_fast.ast   its final lap music
      minimap.json         the minimap's position
      course_images/
    Some Track Pack/
      Track One/
        trackinfo.ini
        track.arc
```

Only `trackinfo.ini` and `track.arc` are needed; the rest are used when the download has them. The app may write a small helper copy named `.ct_*.arc` next to a track: leave it there.

## Play

On the mode page, below the game's own modes:

- **Single Race:** one race against computer karts. Pick the engine class, your characters and kart, then any course: the game's 16 or one of yours. When a one player race ends, choose **Race Again**, **Choose Course** (back to the course list), **Watch Replay** or **Quit to Title**. With two players the game's own end of race screens follow.
- **Custom Cup:** a four-race Grand Prix of your own. After the characters and kart, choose **New Cup**, name it, pick four courses (yours, the game's, or a mix) and save. Then **Play**. You can **Edit** or **Delete** a cup later. Up to 24 cups.

Cups are kept in `mods/tracks/cups.ini`. They remember each track by its folder, so renaming or moving a track folder takes it out of its cups.

## Good to know

- **Standard game, in English:** set **Mods > Level pack** to OFF. The two rows are not there with MKDD Plus, Retro Track Grand Prix or another language.
- Custom tracks are not used in LAN play.
- A custom race keeps no Time Trial records.
- A track is built on one of the game's courses (`replaces` in `trackinfo.ini`) and uses that course's objects and behaviour.
- Extra code patches that some tracks ask for (the MKDD Extender's) are not applied, so those parts will not behave as the download page describes.
- A very large track (a `track.arc` over about 5.7 MB) cannot load: the game's own course plays instead.

## If something is wrong

| Problem | Check |
|---|---|
| No **Single Race** or **Custom Cup** rows | Level pack is OFF, the language is English, and **Game > Single player battle mode** is ON |
| A track is not in the list | It is unzipped, its folder has both `trackinfo.ini` and `track.arc`, it is a race track (not an arena), and you started the game again |
| The game's own course loads instead | The track is too large |
| A track crashes or looks broken | Try it with another track to compare, then see [Reporting bugs](https://github.com/digdat0/mkdd-nx#reporting-bugs): turn logging on and say which track and where you got it |
