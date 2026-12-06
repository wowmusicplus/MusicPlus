# Changelog

All notable changes to MusicPlus. Versions are for WoW Forever 1.60.1 (Interface 16001).

## 0.7.0

Changes since 0.6.2:

- 60 new songs, 6 each for 10 endgame zones: Eastern Plaguelands, Western Plaguelands, The Hinterlands, Burning Steppes, Searing Gorge, Blasted Lands, Un'Goro Crater, Azshara, Felwood and Silithus.
- Each of those zones now has 12 custom songs: its 6 new ones plus the 6 it already borrowed from an earlier zone (same files, not copied).
- New and borrowed songs strictly alternate whenever the zone's playlist is built (entering the zone, new round): new, borrowed, new, borrowed, with each group shuffled independently. The next round starts with the opposite kind of the last song played, so two new or two borrowed songs never play back to back, also across the end of a round.
- Works with Track Order: *Classic tracks first* plays the classics, then the 12 alternating songs; *Interlace* alternates classic and custom songs, and the leftover custom songs still alternate; *MusicPlus Tracks Only* alternates the whole round.
- `/mplus status` shows "(6 new + 6 borrowed songs, alternating)" in those zones.
- Moonglade, Winterspring and Deadwind Pass are unchanged (still reuse an earlier zone's songs).
- "Play music from all zones" now covers 228 unique songs (no alternation there).
- Tip: after installing, fully restart the game; WoW doesn't see new audio files on `/reload`.

## 0.6.2

Changes since 0.6.1:

- MusicPlus now covers all 47 Classic zones (6 capitals, 7 starting zones and 34 leveling zones, levels 1–60, plus Zephras Isle).
- 13 more leveling zones, each with its own original Classic tracks, reuse an existing zone's 6 custom songs (same files, not copied): The Hinterlands (Dustwallow Marsh), Searing Gorge (The Barrens), Blasted Lands (Badlands), Azshara (Elwynn Forest), Felwood (Teldrassil), Un'Goro Crater (Stranglethorn Vale), Burning Steppes (Durotar), Western Plaguelands (Tirisfal Glades), Eastern Plaguelands (Duskwood), Winterspring (Darkshore), Silithus (Westfall), Deadwind Pass (Desolace), Moonglade (Zephras Isle; plays even when Zephras Isle is off).
- New **Track Order** option (Music page, under Song Selection Mode): "Classic tracks first" (default, as before) or "Interlace", which alternates classic tracks and MusicPlus songs, starting with a classic track. Only used with "Classic Tracks and MusicPlus"; greyed out for "MusicPlus Tracks Only". Also `/mplus order first` / `interlace`. Changing it starts a fresh round right away.
- Tavern music keeps playing in the Revantusk Village hut (The Hinterlands).
- "Play music from all zones" still covers 168 unique songs (reused files are not added a second time).

## 0.6.1

Changes since 0.6.0:

- New music for 9 more leveling zones (levels 25–50), 6 songs each: Thousand Needles, Arathi Highlands, Desolace, Alterac Mountains, Dustwallow Marsh, Swamp of Sorrows, Badlands, Feralas and Tanaris.
- Stranglethorn Vale redo: all 6 songs replaced with new ones.
- Tavern music keeps playing in the new zones' inns: Shadowprey Village hut (Desolace), Theramore inn and ships (Dustwallow Marsh), the Zul'Farrak troll den (Tanaris).
- 34 zones in total; "Play music from all zones" now covers 28 leveling zones (168 songs).
- Changing Leveling Zone Music now starts the rotation fresh at the custom songs.

## 0.6.0

Changes since 0.5.19:

- New **Song Selection Mode** option (Music page): "Classic Tracks and MusicPlus" (default, as before) or "MusicPlus Tracks Only", which plays only the MusicPlus songs in every zone, the 6 capitals included. City intros still play if enabled. Also `/mplus songs classic` / `only`.
- New optional **now-playing widget** (off by default): a small movable bar with the MusicPlus logo, the current song and Previous / Replay / Skip buttons, plus Lock, Reset position and a Widget size slider (50–200%). Also `/mplus widget` and `/mplus prev`.
- The `/mplus` window now has pages (General, Music, Widget) in a left navigation column, under the "Welcome to MusicPlus" header with a Now Playing line and a Skip button. Every option keeps its full description.
- Fix: the Music volume slider now shows in WoW Forever.
- MusicPlus logo in the AddOns list.

## 0.5.19

Changes since 0.5.18:

- Darker new music for Durotar and The Barrens (6 songs each).
- City intro tooltip now lists all six capitals.

## 0.5.18

Changes since 0.5.16:

- New music in Tirisfal Glades and an updated Undercity song.
- Capital cities now play their original intro music when you arrive (toggle in /mplus).
- MusicPlus is now off by default in Zephras Isle, where Blizzard's scripted music plays; you can turn it on in /mplus while in the zone.

## 0.5.16

Changes since 0.5.15:

- Updated music in Hillsbrad Foothills: "Southshore Versus Tarren Mill" and "Apothecary Lydon's Experiment" are calmer takes (same titles and file names).

## 0.5.15

Changes since 0.5.14:

- Updated music in Thunder Bluff: "Magatha Grimtotem's Dusk" and "Mists of the Pools of Vision" are new takes (same titles and file names).

## 0.5.14

Changes since 0.5.12:

- Fixed the Music volume getting stuck at 0 after entering some inns (for example the Scarlet Raven Tavern in Darkshire), which also kept the tavern music from playing. Your Music volume is now always put back after the fade-out, and MusicPlus checks it again at login, `/reload`, loading screens and zone changes. If an older version left your Music volume at 0, the first load of this version sets it back to your last volume (or the game default of 40%) once and says so in chat.
- Updated music in Stonetalon Mountains: "Protect Kaya Flathoof" is now a calmer take (same title and file name).

## 0.5.12

Changes since 0.5.10:

- Renamed all 150 custom songs with titles drawn from the lore of vanilla WoW and earlier Warcraft games (same songs, same zones). The song files in each zone folder carry the new names.
- Song titles now show proper punctuation in game, e.g. "Vol'jin's Counsel" and "Hakkar Sleeps in Zul'Gurub", in the "Now playing" chat line, `/mplus status`, `/mplus test` and the options window. File names stay without apostrophes.

## 0.5.10

Changes since 0.5.7:

- Added music for Zephras Isle, the Skyborne starting zone (25 zones in total).
- New option to disable MusicPlus for the current zone only (`/mplus zone on` / `off`, `/mplus zone clear` turns every zone back on).
- Updated music in Ashenvale.
- Small options window tweaks: both Leveling Zone Music choices now have a description, and the "Got it" button is now "Close".

## 0.5.7

- Combined the welcome and options windows into one window, opened with `/mplus`.
- Added a Leveling Zone Music option: play music from just the current zone, or from all leveling zones. Also available as `/mplus pool zone` or `/mplus pool all`.

## 0.5.6

Changes since 0.5.2:

- Updated music in various zones to improve their themes.
- Flight path fix: music no longer switches zones while you're on a flight path; it checks your zone shortly after landing. Walking across a zone border now waits a few seconds before switching, so brief border crossings don't interrupt the music.

## 0.5.2

- New **"Welcome to MusicPlus"** window, shown once, about 2 seconds after the first loading screen (after combat if you're fighting). It has one line on what MusicPlus does, plus the **Loop music**, **Show song titles** and **background sound** options with short descriptions. These are the same settings as in `/mplus` and Options → AddOns, kept in sync. It ends with the note "Type /mplus at any time to open the options window again." and a **Got it** button (X and Escape close it too).
- It's remembered in `MusicPlusDB.welcomeShown` as soon as it opens, so `/reload`, relogging and later loading screens don't show it again. Existing users see it once too.
- New `/mplus welcome` to reopen it.
- Nothing else changed: music, timing and chat output are exactly as in 0.5.1.

## 0.5.1

Two new options in the window (and Options → AddOns → MusicPlus), saved in `MusicPlusDB`:

- **Loop music** (default ON, unchanged behavior: the next song starts as soon as one ends). OFF works like the game's own zone music with its Loop Music option off: after each song, 3–5 minutes of silence (random), then the next song. 3–5 minutes is the game's own silence between zone-music tracks (the same for every zone MusicPlus covers). During the silence MusicPlus keeps the Music channel with a silent placeholder, so the game's zone music stays quiet too. Skip, or ticking Loop music again, starts the next song at once. Inns, leaving the zones, `/mplus off` and zone changes work the same as during a song. After a loading screen the silence just continues. The game's own Loop Music option is never touched.
- **Show song titles in chat** (default OFF): the "Now playing: ..." chat line on song changes only appears when this is ticked. The window, `/mplus status` and `/mplus now` always show the song (or the silence).
- New `/mplus loop [on/off]` and `/mplus titles [on/off]`. `/mplus status` shows both options.

## 0.5.0

- **21 new zones (24 in total)**, each with its own original Classic tracks (day and night) and 6 custom songs in a folder named after the zone (126 new songs):
  - Capitals: Ironforge, Darnassus, Orgrimmar, Thunder Bluff, Undercity
  - 1–10: Dun Morogh, Teldrassil, Durotar, Mulgore, Tirisfal Glades
  - 10–25: Loch Modan, Darkshore, Silverpine Forest, The Barrens
  - 15–30: Redridge Mountains, Stonetalon Mountains, Duskwood, Ashenvale
  - 20–45: Wetlands, Hillsbrad Foothills, Stranglethorn Vale
- Every capital beats the zone around it (Ironforge is never Dun Morogh, Undercity is never Tirisfal).
- Inns: MusicPlus only stops where the game has real inn/tavern music in the Forever data, found by position + indoors (with the 0.4.4 hysteresis), plus the subzone name where there is one. Everywhere else, including inns without their own music (Razor Hill, Crossroads, Tarren Mill ...), the rotation keeps playing. The outdoor troll villages Sen'jin Village, Malaka'jin and Zoram'gar Outpost play tavern drums outdoors, but they're villages, not inns: outdoors there the rotation keeps playing (only Sen'jin's big hut and the Malaka'jin den stop it).

## 0.4.5

- Songs **fade out** instead of cutting off: 2 s when entering an inn, 1.5 s when leaving the zones or on `/mplus off` (Music volume ramped to 0 in small steps, then the song stops and your volume is put back while the game's music restarts).
- Your volume is always restored: fade done or cancelled, walking back out mid-fade, `/mplus off`/`on`/`mode`/`test`, loading screens, logout, `/reload`, even a crash.
- A volume change during a fade becomes the kept volume; the `/mplus` slider never shows the fading value.

## 0.4.4

- No more jumping between inn music and the rotation while moving around inside an inn. Once in an inn, MusicPlus stays in inn mode until you're clearly out: 5 checks in a row (2.5 s) outdoors, or 2 checks well away from the building (10 yards past its area). Short "outdoors" readings on stairs and in doorways are ignored. Entering still needs two checks in a row inside and indoors.
- Applies to every position-based inn spot (Lion's Pride Inn, Slaughtered Lamb, spots saved with `/mplus inn`).
- Lion's Pride Inn area slightly larger.

## 0.4.3

- Lion's Pride Inn works in Forever: the subzone inside is just "Goldshire", so it's now found by position + indoors (two circles covering the whole building). The subzone name stays as a fallback. The blacksmith next door is not caught.

## 0.4.2

- The rotation keeps playing in the Gilded Rose, Pig and Whistle Tavern and Blue Recluse: they have no inn music in Forever. MusicPlus now only stops where the game plays real inn/tavern music: the Slaughtered Lamb bar floor (Stormwind) and the Lion's Pride Inn (Goldshire).

## 0.4.1

- Stormwind inns are found by position (map coordinates) plus "indoors", since in Forever they have no subzone of their own. Position is checked every 0.5 s and must be seen twice before anything changes, so doorways don't flicker.
- `/mplus inn` saves your current position as an inn spot (kept in `MusicPlusDB`, coordinates printed); `/mplus inn list` / `clear`; new `/mplus where`.
- The game's own music now comes back right away when MusicPlus stops (inn, leaving the zones, `/mplus off`, end of `/mplus test`). Music off in your settings stays off; Ambience is untouched.

## 0.4.0

- Two new zones: **Elwynn Forest** (3 original forest tracks + 6 custom songs) and **Westfall** (4 original plains tracks + 6 custom songs).
- Northshire counts as Elwynn; the Lion's Pride Inn (Goldshire) keeps its inn music. Stormwind is always detected as Stormwind, never as Elwynn.
- Walking between zones switches to the new zone's rotation (checked twice, about 1 s apart).
- Sound mode fix: Stormwind's zone-music mute list now also has the re-encoded files Forever actually plays, so the city's own music is muted during custom songs.

## 0.3.0

- New rotation: all 8 original Stormwind tracks (shuffled), then all 6 custom songs (shuffled), then a fresh shuffle of both. Reshuffled every time you enter Stormwind; the last song heard never starts the next round.
- Position shown as "Original 3/8" / "Custom 2/6" in chat, the window and `/mplus status`.
- Zone setup moved into one data table so more zones can be added later.

## 0.2.0

- Plays on the Music channel instead of Ambience. Game music is no longer switched off, and ambient sounds are untouched.
- New options window (`/mplus`) and Settings → AddOns panel with Enable, "Play music when game is in background" (default ON, remembered) and a Music volume slider.
- New `/mplus replay`, `/mplus mode`, `/mplus help`. Restarts the song after loading screens. Settings are saved (`MusicPlusDB`).

## 0.1.2

- Alt-tab: a song cut off by the game is detected and the same song restarts when you're back, instead of silence until the next song.
- New `/mplus bgsound` and `/mplus debug`. `/mplus status` shows the "Sound in Background" setting.

## 0.1.1

- Alt-tabbing no longer skips to the next song. Songs now advance only when their length is up.
- Exact lengths for the original tracks.
- Leaving Stormwind or entering an inn is double-checked (about 1 s) before the music stops, so a single glitchy zone reading can't restart the rotation.
