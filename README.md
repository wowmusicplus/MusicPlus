# MusicPlus

**Additional zone music for WoW Forever (Classic 1.60.1).** MusicPlus adds 264 unique custom songs: 6 per zone across all 47 Classic zones (12 in the 10 endgame zones), covering all 6 classic capitals, every Alliance and Horde zone from level 1 to 60, and Zephras Isle, the Skyborne starting zone. Each new song is written around the mood of its zone. In 10 endgame zones the 6 new songs alternate with 6 songs borrowed from an earlier zone; 3 more zones still reuse another zone's songs (same files, not copied). By default each zone plays its original Classic tracks first, then its 6 custom songs, shuffled and blended seamlessly; Track Order can also interlace the two, starting with a classic track. Inns with their own tavern music keep it, unchanged, and you can choose between continuous music or the original experience, with gaps of silence between songs.

- Client: WoW Forever (classic-style beta), version 1.60.1, TOC Interface `16001`
- Current version: **0.7.0**

> **Get the addon from the [Releases page](https://github.com/wowmusicplus/MusicPlus/releases/latest)**, not the green **Code** button. The Code download is only the source and has **no songs** in it.

Also available on [CurseForge](https://www.curseforge.com/wow/addons/musicplus).

---

## What it does

In each supported zone, MusicPlus plays:

1. **All of that zone's original Classic tracks** (day and night together), in a shuffled order. These are played straight from your game client by file ID, so they aren't included in the download.
2. **Then all 6 new songs** for that zone, also shuffled.
3. Then it starts over with a fresh shuffle of both groups.

A few details:

- Every time you enter a zone (login, crossing a border, walking out of an inn) you get a new shuffle, and the song you just heard is never the first one of the next round.
- Capitals always count as the capital, never as the zone around them (Stormwind is never Elwynn, Ironforge is never Dun Morogh, Undercity is never Tirisfal).
- Capital cities (Stormwind, Ironforge, Darnassus, Orgrimmar, Thunder Bluff, Undercity) play their original Blizzard city intro once when you arrive, then the rotation starts. It replays at most once an hour and can be turned off in `/mplus`.
- The songs play on the game's **Music** channel, so the game's own **Music volume** controls how loud they are. Ambience and all other sounds are left alone.
- When MusicPlus stops (an inn, leaving the supported zones, `/mplus off`), the song **fades out smoothly** and the game's own music comes right back. Your Music volume is always put back exactly as it was.

### The 47 zones

6 capital cities, 7 starting zones and 34 leveling zones, from level 1 to 60. The number after each zone is how many original Classic tracks it has. Every zone also has 6 custom songs (12 in the 10 endgame zones); 13 leveling zones reuse another zone's songs (same files, not copied).

| Group | Zones |
|---|---|
| Capital cities | Stormwind (8), Ironforge (3), Darnassus (3), Orgrimmar (2), Thunder Bluff (3), Undercity (3) |
| Starting zones (1–10) | Elwynn Forest (3), Dun Morogh (7), Teldrassil (5), Durotar (4), Mulgore (4), Tirisfal Glades (6), Zephras Isle (24, levels 1–12) |
| Leveling zones (10–50) | Westfall (4), Loch Modan (3), Darkshore (4), Silverpine Forest (6), The Barrens (6), Redridge Mountains (3), Stonetalon Mountains (6), Duskwood (6), Ashenvale (5), Wetlands (5), Hillsbrad Foothills (3), Stranglethorn Vale (6), Thousand Needles (4), Arathi Highlands (7), Desolace (6), Alterac Mountains (3), Dustwallow Marsh (5), Swamp of Sorrows (3), Badlands (6), Feralas (6), Tanaris (6) |
| Leveling zones (40–60) | The Hinterlands (3), Searing Gorge (4), Blasted Lands (6), Azshara (3), Felwood (2), Un'Goro Crater (3), Burning Steppes (4), Western Plaguelands (3), Eastern Plaguelands (3), Winterspring (7), Silithus (6), Deadwind Pass (6), Moonglade (4) |

**13 of these zones reuse another zone's custom songs** (same files, not copied). Each still plays its own original Classic tracks. Since 0.7.0, 10 of the 13 (all except Moonglade, Winterspring and Deadwind Pass) also have 6 songs of their own, and play all 12 with new and borrowed songs strictly alternating: a new song, then a borrowed one, and so on, each group shuffled; the next round starts with the opposite kind of the last song played. With Track Order *Interlace* the classic tracks alternate with these songs first, then the alternation continues through the leftovers. Moonglade uses Zephras Isle's songs but plays even when MusicPlus is off in Zephras Isle.

| Zone | Reuses the songs from |
|---|---|
| The Hinterlands | Dustwallow Marsh |
| Searing Gorge | The Barrens |
| Blasted Lands | Badlands |
| Azshara | Elwynn Forest |
| Felwood | Teldrassil |
| Un'Goro Crater | Stranglethorn Vale |
| Burning Steppes | Durotar |
| Western Plaguelands | Tirisfal Glades |
| Eastern Plaguelands | Duskwood |
| Winterspring | Darkshore |
| Silithus | Westfall |
| Deadwind Pass | Desolace |
| Moonglade | Zephras Isle |

Zones that share music in the game share the same originals. For example, Elwynn, Loch Modan, Redridge and Hillsbrad all use the Forest tracks. Zephras Isle counts as one zone: all of the isle's music (Valanaar included) is played as its originals.

**Zephras Isle is off by default** because Blizzard's scripted music plays there. You can turn MusicPlus on there in `/mplus` while in the zone (or with `/mplus zephras on`).

---

## Install

1. Go to the **[Releases page](https://github.com/wowmusicplus/MusicPlus/releases/latest)** and download **`MusicPlus-v0.7.0.zip`** (under *Assets*).
   Don't use the green **Code → Download ZIP** button: that one has no songs.
2. Extract the zip into your WoW Forever AddOns folder so the path looks exactly like this:
   ```
   World of Warcraft\_classic_beta_\Interface\AddOns\MusicPlus\MusicPlus.toc
   ```
   The zip already contains the `MusicPlus` folder, so extract it straight into `AddOns`. Make sure you don't end up with `MusicPlus\MusicPlus\...`.
3. Start the game. At character select, click **AddOns** and make sure **MusicPlus** is enabled (tick *Load out of date AddOns* if it's listed as out of date).
4. Log in. You should see `MusicPlus: v0.7.0 loaded (47 zones)` in chat, and the MusicPlus window pops up once to welcome you.

**Nothing to hear?** Check that the game's Music is turned on and its volume is up. `/mplus status` warns you if Music is off. `/mplus test` plays one of the custom songs anywhere, as a quick check.

---

## Options

Type **`/mplus`** to open the MusicPlus window, which holds all the options. At the top it shows the song playing now (or a countdown during a silence) with a **Skip** button. Below that, a navigation column on the left switches between three pages: **General**, **Music** and **Widget**. The window remembers the last page you opened. Drag it to move it; X, Escape or **Close** closes it. Most options are also under **Game Menu → Options → AddOns → MusicPlus**. Disable MusicPlus for this zone, Leveling Zone Music, Song Selection Mode and the widget's size and reset are only in the `/mplus` window.

| Option | Default | What it does |
|---|---|---|
| **General page** | | |
| Enable MusicPlus | On | Turns the addon on or off. |
| Disable MusicPlus for this zone: *zone* | Off | Shows the zone you're in. **Ticked:** MusicPlus stays quiet in that zone only and the game's own music plays there; other zones aren't affected. Saved per zone, so it stays off until you untick it there. Greyed out outside the MusicPlus zones. Same as `/mplus zone off` / `on`. |
| Disable MusicPlus in Zephras Isle | **On (ticked)** | Shown only while you're in Zephras Isle. Untick to let MusicPlus play there (not recommended, since Blizzard's scripted music plays there). |
| Loop music | **On** | Songs play back to back. **Off:** after each song there's a random 3–5 minutes of silence before the next one, like the game's own music with its Loop Music option off. Nothing plays during the silence, including the game's zone music. |
| Show song titles in chat | **Off** | **On:** prints `Now playing: <song> (Original 3/8)` in chat at every song change. The window and `/mplus status` always show the current song either way. |
| Play music when game is in background | **On** | The game's "Sound in Background" setting, so alt-tabbing doesn't interrupt the music. If you turn it off, MusicPlus remembers that. |
| Music volume slider | – | The same as the game's Music volume. |
| **Music page** | | |
| Leveling Zone Music | **For this zone only** | **For this zone only:** each zone plays its own songs. **Play music from all zones:** in the starting and leveling zones, the zone's own original tracks play first, then the custom songs from all of those zones (228 unique songs; zones that reuse another zone's songs don't add those files twice; the new/borrowed alternation applies to *For this zone only*), shuffled. Capital cities always play only their own songs. Changing this setting starts the rotation fresh at the custom songs. |
| Song Selection Mode | **Classic Tracks and MusicPlus** | **Classic Tracks and MusicPlus:** plays both the original Classic tracks and the MusicPlus songs (see Track Order). **MusicPlus Tracks Only:** every zone, the 6 capitals included, plays only its MusicPlus songs. City intros still play if *Play city intro on arrival* is on. Takes effect from the next song. Same as `/mplus songs classic` / `only`. |
| Track Order | **Classic tracks first** | Only used when Song Selection Mode is *Classic Tracks and MusicPlus* (greyed out for *MusicPlus Tracks Only*). **Classic tracks first** (default): all classic tracks (shuffled), then all MusicPlus songs (shuffled). **Interlace:** alternates classic tracks and MusicPlus songs, starting with a classic track; if one kind runs out, the rest of the other kind finish the round. Changing it starts a fresh round right away. Same as `/mplus order first` / `interlace`. |
| Play city intro on arrival | **On** | Plays the capital's original intro music when you arrive (at most once an hour per city), then the rotation. |
| **Widget page** | | |
| Show MusicPlus widget | **Off** | A small movable bar with the MusicPlus logo, the song playing now and **Previous**, **Replay** and **Skip** buttons. Hover it for the title, zone and position in the rotation. Drag it to move it; right-click it to lock or unlock it. Its position is saved. Hidden while MusicPlus is off. |
| Lock widget position | Off | **On:** the widget can't be dragged. Right-clicking the widget does the same. |
| Reset position | – | Moves the widget back to its default place (top center). Its size stays. |
| Widget size slider | 100% | 50–200%. The widget stays in place while you resize it. Same as `/mplus widget scale 50-200`. |

### First login

The first time MusicPlus loads, this window opens by itself once as a welcome. After that, type **`/mplus`** to open it any time.

---

## Commands

Use `/mplus` or `/musicplus`.

| Command | What it does |
|---|---|
| `/mplus` | Open or close the options window (also `/mplus options`) |
| `/mplus status` or `/mplus now` | Show what's playing, the zone, the position in the rotation and your settings |
| `/mplus skip` | Next song |
| `/mplus off` / `/mplus on` | Turn MusicPlus off (the game's music comes back) / back on |
| `/mplus replay` | Restart the current song from the beginning |
| `/mplus prev` | Play the previous song again (the widget's **Previous** button) |
| `/mplus loop [on/off]` | Loop music on or off (no argument toggles it) |
| `/mplus titles [on/off]` | Song titles in chat on or off (no argument toggles it) |
| `/mplus zone [on/off]` | Turn MusicPlus off / on for the zone you're in only (no argument shows this zone's setting and the disabled zones); `/mplus zone clear` turns every zone back on |
| `/mplus pool [zone/all]` | Leveling Zone Music: `zone` = this zone's songs only, `all` = songs from all leveling zones (no argument shows the current choice) |
| `/mplus songs [classic/only]` | Song Selection Mode: `classic` = original tracks and MusicPlus songs, `only` = MusicPlus songs only (no argument shows the current choice) |
| `/mplus order [first/interlace]` | Track Order, with Classic Tracks and MusicPlus: `first` = all classic tracks then all MusicPlus songs (default), `interlace` = alternate, starting with a classic track (no argument shows the current choice) |
| `/mplus widget [on/off]` | Show or hide the now-playing widget (no argument toggles it); `/mplus widget lock` / `unlock` locks or unlocks its position, `/mplus widget reset` moves it back to the top center, `/mplus widget scale 50-200` sets its size in percent |
| `/mplus intro [on/off/test]` | City intro on arrival on or off; `test` plays this city's intro now |
| `/mplus zephras [on/off]` | MusicPlus on or off in Zephras Isle (no argument shows the setting) |
| `/mplus bgsound` | Toggle "Sound in Background" |
| `/mplus welcome` | Open the MusicPlus window (same as `/mplus`) |
| `/mplus test` / `/mplus stop` | Play a custom song anywhere, as a sound check / stop the test |
| `/mplus where` | Show your map ID, position, zone, subzone and whether it counts as an inn |
| `/mplus inn` | Save the spot you're standing on (inside an inn) as an inn; `/mplus inn list` shows saved spots and `/mplus inn clear` removes them |
| `/mplus mode` | Switch playback method between `music` (default) and `sound` (for troubleshooting only) |
| `/mplus debug` | Show debug lines |
| `/mplus help` | List the commands |

---

## Inns

MusicPlus steps aside wherever the game plays **real tavern music**, so you still get the proper inn atmosphere. When you walk into one of these inns, the current song fades out over 2 seconds and the tavern music starts. When you walk back out, a fresh rotation begins.

| Zone | Inns with tavern music |
|---|---|
| Stormwind | The Slaughtered Lamb, bar floor (not the basement) |
| Elwynn Forest | Lion's Pride Inn, Goldshire (the whole building, including upstairs and cellar) |
| Ironforge | The Stonefire Tavern, Bruuk Barleybeard's bar (Military Ward), Cask 'n' Anvil (Great Forge) |
| Dun Morogh | Thunderbrew Distillery, Kharanos |
| Tirisfal Glades | Gallows' End Tavern, Brill |
| Durotar | The big hut in Sen'jin Village |
| Loch Modan | Stoutlager Inn, Thelsamar |
| Silverpine Forest | The inn in Pyrewood Village |
| The Barrens | Ratchet inn |
| Redridge Mountains | Lakeshire Inn |
| Stonetalon Mountains | The troll den at Malaka'jin |
| Duskwood | Scarlet Raven Tavern, Darkshire |
| Wetlands | Deepwater Tavern and the ship at Menethil, Dun Modr tavern, The Drunken Dwarf |
| Hillsbrad Foothills | Southshore inn |
| Stranglethorn Vale | The Salty Sailor Tavern (Booty Bay), the troll hut outside Zul'Gurub |
| Darkshore | The hut in the hidden troll village in the far north-east |
| Desolace | The hut in Shadowprey Village |
| Dustwallow Marsh | Theramore inn and the ships at Theramore |
| Tanaris | The troll den at Zul'Farrak |
| The Hinterlands | Revantusk Village hut |

Good to know:

- **Other inns keep the rotation playing.** Places like the Gilded Rose, Razor Hill, the Crossroads, Bloodhoof Village, Astranaar, Auberdine, Tarren Mill and Grom'gol have no tavern music of their own in WoW Forever (the game plays the normal zone music there), so MusicPlus keeps going.
- Inns are recognized by your position plus being indoors. You need to be inside for about a second before the music switches, and it only switches back once you've clearly left, so doorways and stairs don't make the music flicker.
- **An inn isn't recognized?** Stand inside it and type `/mplus inn`. That saves the spot and prints its coordinates. Please [open an issue](https://github.com/wowmusicplus/MusicPlus/issues) with that line (or the output of `/mplus where`) so it can be built in.

---

## Quick check (optional)

1. `/reload`: chat says `MusicPlus: v0.7.0 loaded (47 zones)`.
2. `/mplus titles on`, then walk into Stormwind: `Now playing: ... (Original 1/8)`. Use `/mplus skip` to get to the custom songs (`Custom 1/6`).
3. Walk into the Slaughtered Lamb bar or the Lion's Pride Inn: the song fades out and tavern music plays. Walk back out: a new rotation starts.
4. Untick **Loop music** and let a song end: silence with a countdown in the window, then the next song 3–5 minutes later.

---

## Notes

- Settings are saved in `MusicPlusDB` (SavedVariables). If the Forever beta doesn't restore SavedVariables on your setup, the defaults come back at every login and the welcome window shows each time. MusicPlus can't do anything about that.
- If "Play music when game is in background" is off, the game cuts the song when you alt-tab. MusicPlus tries to restart it when you come back; if it ever misses, type `/mplus replay`.

See [CHANGELOG.md](CHANGELOG.md) for the version history.

---

## Music credits

- **Custom songs:** the 264 unique custom songs (6 per zone, 12 in the 10 endgame zones; 3 zones reuse another zone's songs) were created by the author with [Suno](https://suno.com) on a Premier plan, which includes commercial rights.
- **Original Warcraft music:** the original zone music is © Blizzard Entertainment. MusicPlus plays it from your own game client; none of it is included in this repository or the release zip.

## License

The **code** (MusicPlus.lua, MusicPlus.toc and the rest of this repository) is released under the [MIT License](LICENSE).

The **custom songs** in the release zip are free to use with this addon, but they are **not** covered by the MIT license and aren't licensed for redistribution on their own.

---

*MusicPlus is an unofficial fan addon. It is not affiliated with or endorsed by Blizzard Entertainment. Built with Grok Bot. World of Warcraft and Warcraft are trademarks of Blizzard Entertainment, Inc.*
