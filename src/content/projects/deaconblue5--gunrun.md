---
title: "deaconblue5/GunRun"
owner: "deaconblue5"
name: "GunRun"
fullName: "deaconblue5/GunRun"
description: "Fan project that recompiles the Metal Slug games into native PC programs, with widescreen, 60fps, HDR and training tools in one launcher. No ROMs included."
sourceUrl: "https://github.com/deaconblue5/GunRun"
stars: 183
forks: 3
language: "C++"
topics: []
license: "GPL-3.0"
defaultBranch: "main"
snapshotDate: "2026-12-29"
pushedAt: "2026-12-29T06:22:30Z"
---

> 本页保存的是公开项目资料快照，阅读过程不需要连接 GitHub。

GunRun

A free fan project that recompiles the Metal Slug games and adds quality of life improvements, all in one
launcher. Metal Slug 1, 2, 2 Turbo, X, 3, 4, 5, 6 and XX as native PC programs, with real widescreen, 60fps, HDR,
shaders, training tools and Score attack.

Created by deaconblue5


  
  


  Download ·
  Trailer ·
  Getting started ·
  Requirements ·
  Games ·
  Widescreen ·
  Controls ·
  Menu ·
  How it works ·
  Roadmap ·
  Questions ·
  Report a bug


  
  Trailer (click to watch on YouTube)


This isn't a remake in a new engine. GunRun runs the games' own original code, recompiled into native PC code.

> [!IMPORTANT]
> **No game files are included.** You need your own ROM sets, and we can't help you find them. GunRun only reads them.
> This is an unofficial fan project. It isn't made, approved or supported by SNK, Sega or anyone else who owns the games.

## Getting started

1. Download GunRun for your system from Releases and unpack it into a new folder.
2. Start `GunRun.exe`, or `gunrun.sh` on Linux.
3. Choose the folder with your ROM sets. GunRun finds the games in it and tells you if something is missing.
4. Pick a game and press Play. The default settings are fine, just play.


## The games

| Game | From | Files you need |
| --- | --- | --- |
| Metal Slug | Neo Geo, 1996 | `mslug.zip` |
| Metal Slug 2 | Neo Geo, 1998 | `mslug2.zip` |
| Metal Slug 2 Turbo | hack of 2 with much less slowdown | `mslug2t.zip` and `mslug2.zip` |
| Metal Slug X | Neo Geo, 1999 | `mslugx.zip` |
| Metal Slug 3 | Neo Geo, 2000 | `mslug3.zip` |
| Metal Slug 4 | Neo Geo, 2002 | `mslug4.zip` |
| Metal Slug 5 | Neo Geo, 2003 | `mslug5.zip` |
| Metal Slug 6 | Atomiswave, 2006 | `mslug6.zip`, and `awbios.zip` if `bios0.ic23` isn't in it |
| Metal Slug XX | Xbox 360 download version, 2010 | `Metal Slug XX (World) (XBLA).zip`, the build of 22 or 10 February 2010 |

The Neo Geo games also need **`neogeo.zip`**, the system's own files, in the same folder. The names are those MAME uses.

### What has to be in each zip

Click a name to see its files. A current MAME set has all of them. The checksums (CRC-32) are what counts: in 1 to 5 and X, a
file with another name is fine if its checksum is the same. Extra files don't matter. 7-Zip shows the checksum in the CRC column when you open the zip.


neogeo.zip: needed by 1 to 5, 2 Turbo and X

| File | CRC-32 |
|---|---|
| `000-lo.lo` | `5a86cff2` |
| `sfix.sfix` | `c2ea0cfd` |
| `sm1.sm1` | `94416d67` |
| `sp-s2.sp1` | `9036d879` |

Only for the home console setting (AES), one of these as well: `neo-epo.bin` (`d27a71f1`) or `neo-po.bin` (`16d0c132`).


Metal Slug: mslug.zip

| File | CRC-32 |
|---|---|
| `201-c1.c1` | `72813676` |
| `201-c2.c2` | `96f62574` |
| `201-c3.c3` | `5121456a` |
| `201-c4.c4` | `f4ad59a3` |
| `201-m1.m1` | `c28b3253` |
| `201-p1.p1` | `08d8daa5` |
| `201-s1.s1` | `2f55958d` |
| `201-v1.v1` | `23d22ed1` |
| `201-v2.v2` | `472cf9db` |


Metal Slug 2: mslug2.zip

| File | CRC-32 |
|---|---|
| `241-c1.c1` | `394b5e0d` |
| `241-c2.c2` | `e5806221` |
| `241-c3.c3` | `9f6bfa6f` |
| `241-c4.c4` | `7d3e306f` |
| `241-m1.m1` | `94520ebd` |
| `241-p1.p1` | `2a53c5da` |
| `241-p2.sp2` | `38883f44` |
| `241-s1.s1` | `f3d32f0f` |
| `241-v1.v1` | `99ec20e8` |
| `241-v2.v2` | `ecb16799` |


Metal Slug 2 Turbo: mslug2t.zip

| File | CRC-32 |
|---|---|
| `941-p1.p1` | `df5d6fbc` |

Everything else comes from Metal Slug 2, so keep `mslug2.zip` in the same folder, or have its files in this zip too.


Metal Slug X: mslugx.zip

| File | CRC-32 |
|---|---|
| `250-c1.bin` | `09a52c6f` |
| `250-c2.bin` | `31679821` |
| `250-c3.bin` | `fd602019` |
| `250-c4.bin` | `31354513` |
| `250-c5.bin` | `a4b56124` |
| `250-c6.bin` | `83e3e69d` |
| `250-m1.bin` | `fd42a842` |
| `250-p1.bin` | `81f1f60b` |
| `250-p2.bin` | `1fda2e12` |
| `250-s1.bin` | `fb6f441d` |
| `250-v1.bin` | `c79ede73` |
| `250-v2.bin` | `ea9aabe1` |
| `250-v3.bin` | `2ca65102` |


Metal Slug 3: mslug3.zip

| File | CRC-32 |
|---|---|
| `256-c1.c1` | `5a79c34e` |
| `256-c2.c2` | `944c362c` |
| `256-c3.c3` | `6e69d36f` |
| `256-c4.c4` | `b755b4eb` |
| `256-c5.c5` | `7aacab47` |
| `256-c6.c6` | `c698fd5d` |
| `256-c7.c7` | `cfceddd2` |
| `256-c8.c8` | `4d9be34c` |
| `256-m1.m1` | `eaeec116` |
| `256-pg1.p1` | `b07edfd5` |
| `256-pg2.p2` | `6097c26b` |
| `256-v1.v1` | `f2690241` |
| `256-v2.v2` | `7e2a10bd` |
| `256-v3.v3` | `0eaec17c` |
| `256-v4.v4` | `9b4b22d4` |
| `neo-sma` | `9cd55736` |


Metal Slug 4: mslug4.zip

| File | CRC-32 |
|---|---|
| `263-c1.c1` | `84865f8a` |
| `263-c2.c2` | `81df97f2` |
| `263-c3.c3` | `1a343323` |
| `263-c4.c4` | `942cfb44` |
| `263-c5.c5` | `a748854f` |
| `263-c6.c6` | `5c8ba116` |
| `263-m1.m1` | `46ac8228` |
| `263-p1.p1` | `27e4def3` |
| `263-p2.sp2` | `fdb7aed8` |
| `263-v1.v1` | `01e9b9cd` |
| `263-v2.v2` | `4ab2bf81` |


Metal Slug 5: mslug5.zip

| File | CRC-32 |
|---|---|
| `268-c1c.c1` | `ab7c389a` |
| `268-c2c.c2` | `3560881b` |
| `268-c3c.c3` | `3af955ea` |
| `268-c4c.c4` | `c329c373` |
| `268-c5c.c5` | `959c8177` |
| `268-c6c.c6` | `010a831b` |
| `268-c7c.c7` | `6d72a969` |
| `268-c8c.c8` | `551d720e` |
| `268-m1.m1` | `4a5a6e0e` |
| `268-p1cr.p1` | `d0466792` |
| `268-p2cr.p2` | `fbf6b61e` |
| `268-v1c.v1` | `ae31d60c` |
| `268-v2c.v2` | `c40613ed` |


Metal Slug 6: mslug6.zip

| File | CRC-32 |
|---|---|
| `ax3001m01.mrom1` | `e56417ee` |
| `ax3001p01.fmem1` | `af67dbce` |
| `ax3002m01.mrom2` | `1be3bbc1` |
| `ax3003m01.mrom3` | `4fe37370` |
| `ax3004m01.mrom4` | `2f4c4c6f` |
| `bios0.ic23` | `719b2b0b` |

`bios0.ic23` can also be in `awbios.zip` in the same folder.


Metal Slug XX: both builds that work

The Xbox 360 download version (XBLA), usually named `Metal Slug XX (World) (XBLA)`. Two builds of it work, from 10 and 22
February 2010. They have the same size, so compare the SHA-1 of `default.xex`:

| | `default.xex`, SHA-1 | Built on |
|---|---|---|
| Works | `7270c76955ca66100d79d1bcb0fe0e5e91340da0` | 2010-02-22 |
| Works, needs GunRun 1.0.2 or newer | `213ae150bc926b09603886906c8964a36aec20d6` | 2010-02-10 |

With any other build, the launcher tells you that it's a different one. Any of these forms works:

- the package as the console has it: one file with a long name, such as `6F367CCC...` or `58410972000D0000`
- a zip or 7z with that file in it
- the folder with the unpacked files: `default.xex` and a `media` folder next to it, also as a zip

The versions for other systems, like PSP and Steam, don't work. GunRun can't open rar files, so unpack those first.


If you have both versions of 2, you choose in the launcher. We recommend Turbo. Leona in XX is a separate add-on: use Add
in XX's Game settings, under Game file.

## Status

| Area | State |
| --- | --- |
| Metal Slug 1, 2, 2 Turbo, X, 3, 4, 5 | Working |
| Metal Slug 6 | Working |
| Metal Slug XX | Working |
| Widescreen, 16:9 and 16:10 | Working in every game. You may still see small faults at the sides |
| Walking and shooting across the whole wide picture | Working in every game |
| 60fps | Working in every game, experimental: short stretches can still run without the extra pictures |
| HDR | Working, tested on the Steam Deck OLED |
| Shaders and borders | Working in every game |
| Save states | Working in 1 to 6. XX has its own save |
| Windows 10 and 11 | Tested the most |
| Linux, x86-64 | New, with much less testing than Windows |
| Mac | Planned, no date yet |
| Online play | Planned for 1.1, see the Roadmap |

Please report anything that looks or plays wrong in Issues. Say which game and mission it was, and add the
log: it's in `user/GunRun/Games//logs`.

## Widescreen


The same moment in Metal Slug X. In 4:3 you only see the front of the tank on the right.

The arcade games are 4:3. GunRun shows more of the level instead of stretching the picture. The sides are filled with the
level's own scenery, taken from your copy of the game. Where a game never had anything there, the scenery is continued.

- **Screen shape:** 16:9, 16:10 or the original 4:3. In 4:3 the Neo Geo games can also show the full 320x224 (Overscan).
- **Play area, Full width:** you walk and shoot across the whole wide picture. Enemies still come at the moment and place
  they did in the arcade, so they can pop in at the sides.
- **Play area, Original:** the same wide picture, but you can only go as far as in the arcade.
- **Demos** play exactly as they were recorded.

## What else it adds

- **60fps (experimental):** an extra picture between every two of the game's own, so everything moves more smoothly. The
  game itself plays the same.
- **Speed, 1 to 5 and X:** Optimized gets rid of most of the original slowdown. Arcade keeps it.
- **Less input lag:** several options, with a readout that shows what they do.
- **Pick a mission:** start any mission, at its beginning or at a later part such as "Part 2: Market". In 1 to 6 you can
  also start right at the boss.
- **Score attack** with a score table for each game.
- **Training:** practice point, rewind (1 to 5 and X), fast forward, input display and hit boxes.
- **Cheats:** first weapon, infinite ammo, grenades, lives, time and vehicle armor, invincibility, and calling in a Slug
  (not in 6). All off unless you turn them on.
- **Capture:** screenshots, videos, and the last 30 seconds as a video.
- **The picture:** RetroArch's shaders with their settings, bilinear filtering, your own shader presets,
  borders for 4:3 and for screens wider than the picture, HDR, V-Sync.
- **Comfort:** autosave at each mission, rapid fire, controller rumble, Vulcan Fix, a softer sound filter, blood color,
  game language, straight to the title.

Not every game has every option. The launcher says which games a setting is for.

## Download

| System | What to get |
| --- | --- |
| Windows 10 or 11, 64 bit | `GunRun-v1.0.3-Windows-x64.zip` |
| Linux, x86-64 | `GunRun-v1.0.3-Linux-x64.tar.gz` |

**Windows:** unpack it anywhere except Program Files, and start `GunRun.exe`. The programs aren't signed. If Windows warns
you, choose More info, then Run anyway.

**Linux:** unpack it on the computer it will run on, because copying through Windows or a USB stick can lose the files'
permissions. Double-click `gunrun.sh` and choose Execute, or type `bash gunrun.sh`. It's a native program, you don't need
Proton. On a Steam Deck, do this in Desktop Mode, then use Add to Steam in the launcher to get the games into Game Mode.

**RecompLauncher:** both downloads carry the file RecompLauncher needs to
start each game by itself. Settings and saves then go into the folder it chooses.

### System requirements

| | Minimum, 1 to 6 | Minimum, XX | Recommended, all games with 60fps on |
| --- | --- | --- | --- |
| System | Windows 10 or Linux, 64 bit | the same | Windows 11 or a recent Linux, 64 bit |
| Processor | 64 bit, 2 cores | 4 cores with AVX2 (Intel Core from 2013, AMD Ryzen) | Core i5-10400, Ryzen 5 3600 or better |
| Graphics | OpenGL 3.3 | Direct3D 12 on Windows, Vulkan on Linux | GeForce GTX 1650, Radeon RX 570 or better |
| Memory | 4 GB | 8 GB | 8 GB |
| Free space | 1 GB, plus your ROMs | the same | the same |

- **Tested on:** a Core i5-11400F with a GeForce RTX 3060 Ti at 1920x1080, and a Steam Deck OLED.
- **The rest is an estimate.** We don't have weaker computers to try. Without AVX2, XX won't start.
- **Heavy shaders** such as crt-royale, and 4K screens, need a stronger graphics card.
- **If a game isn't smooth,** turn off 60fps first, then the shader.

Is yours below this and it still runs well, or the other way round? Please tell us in Issues.

The first start of Metal Slug 6 takes about half a minute. The first start of XX unpacks the game and makes the scenery for
the sides, which can take a few minutes. Both happen only once.

### Settings, Steam and starting a game directly

You can start a game from the launcher, from Steam, from a desktop shortcut or with its own program, such as `mslug.exe`.
They all use the same settings and saves, in the folder `user` next to the program.

- **Global settings** in the launcher apply to every game.
- **Game settings**, and what you change in a game's own menu, apply only to that game. "Use global settings" on the
  game's page takes that back.
- **Buttons** are shared by all games, also when you change them in a game's menu. To give one game its own, use the
  Controllers page.
- **Add to Steam** and **Add shortcut** start the game through GunRun without opening the launcher's window. If you move
  the folder, add them again.
- Some settings count from the next start of the game. The menu says so where that is the case.
- **A newer version:** from 1.0.2 on, the launcher tells you when there is one, and Update installs it. You can also
  unpack it over the old folder. Settings and saves stay either way. To turn the check off, go to Global settings, Updates.
- **From a front-end or a command line:** `GunRun.exe --play mslug2` starts a game without the launcher's window, and
  quitting takes you back. On Linux it's `./gunrun --play mslug2`. The names are `mslug`, `mslug2`, `mslugx`, `mslug3`, `mslug4`, `mslug5`, `mslug6` and
  `mslugxx`. Add `--esc-quits` and Esc closes the game right away. F1 still opens the menu. There is also a setting for
  that, "Esc closes the game".
- Don't start the programs in the folder `engine` yourself. They need the launcher to tell them where your files are.

## Controls

Change them on the launcher's Controllers page or in a game's menu.

| Action | Player 1 | Player 2 | Gamepad (Xbox names) |
| --- | --- | --- | --- |
| Move | ↑ ↓ ← → | W A S D | D-pad or left stick |
| Shoot | Z | G | X |
| Jump | X | H | A |
| Grenade | C | J | B |
| D (1 to 5 and X) | V | K | Y |
| Change weapon (6 and XX) | V | K | RB |
| Slug attack (6), Special / Frontal attack (XX) | B | L | LB |
| Special action (XX) | N | Y | Y |
| Throw weapon (XX) | M | U | LT |
| Special melee attack (XX) | , | I | RT |
| Start | 1 | 2 | Start |
| Coin (with Free play off) | 5 | 6 | Select / Back |

| Key | Does |
| --- | --- |
| Esc or F1, or the gamepad's Guide button | The menu |
| F11 or Alt+Enter | Full screen. As a window, drag it to the size you like: each game remembers it |
| F12 | A screenshot |
| F5 / F9 (3 to 6) | Save state / load state. In 1, 2 and X, use the menu |
| Tab (held, with Fast forward on) | Fast forward |
| R (held, with Rewind on) | Rewind |

## Menu

Every game has the same menu. A game leaves out what it doesn't have.

- **Game:** screen shape, play area, speed, difficulty, lives, time limit, continues, free play, blood, game language,
  arcade (MVS) or home console (AES), and more.
- **Display:** picture size, borders, shaders, HDR, V-Sync, 60fps, input lag readout.
- **Audio:** volume, sound filter, mute in the background.
- **Controls:** buttons, rapid fire, rumble, less input lag.
- **System:** autosave, pause when you switch away, Esc closes the game.
- **Training, Cheats, Capture:** see above.

## How it works

### The recompilation

The arcade games are 68000 machine code. A translator goes through that code and writes C and C++ that does the same thing,
and a normal compiler turns the result into a PC program. It's called static recompilation, and it all happens before you
download anything. The translated code can be entered at about 34,000 places in Metal Slug 1, 50,000 in 2 and 64,000 in X.
6 was SH-4 code for the Atomiswave, and XX was PowerPC code for the Xbox 360.

Your ROM set still supplies the graphics, the sound and the game's other data. The translation, and the code that stands in
for the console's graphics and sound chips, are based on work done by:

- **sp00nznet:** neogeorecomp, for 1, 2, 2 Turbo and X, in
  Danilo P. da Silva's version
- **Tommy McLeroy:** neogecomp and recomp-common, for 3, 4, 5, the launcher and all
  the menus
- **PocketLucho, flyinghead and the Flycast contributors:**
  Dolphin Blue - Recomp and
  Flycast, for 6
- **FluffyQuack, Tom Clay and the Xenia project:**
  the Metal Slug XX port and
  ReXGlue, for XX

### Why we built on other recomps

People in this community had already worked out how to recompile these games, and they did it well. Starting over would have
meant spending that time on something that already existed.

So we started from their work and put our time into what we wanted to add: real widescreen, 60fps, training tools, Score
attack and one launcher for everything. That took a lot of time by itself. The sides of the picture alone were gone through
game by game, scene by scene. GunRun wouldn't exist without the people above, and we're very grateful to them.

### Making a 4:3 game wide

The Neo Geo draws a picture of 320x224 pixels. We draw 400x224 for 16:9, which adds 40 pixels on each side (360x224 for
16:10).

The Neo Geo has no background layers. Apart from the text on top, everything you see is made of sprites, backgrounds
included. The console can show 381 of them, with at most 96 on one line, and the game only sets up the ones that fit its
4:3 screen. If we asked it for more, it would run out. So we leave its list alone, look up the level's map, work out which
columns come next, and draw those ourselves with the tiles in your ROM. The game never knows they're there.

That works as long as the level goes on past the old screen, and mostly it does. In some places, boss rooms for example, the
artists stopped at the edge. There we continue or mirror what they drew, one scene at a time.

Walking and shooting is a separate job, because the games keep you inside the old screen and remove your shots at its edge.
With Full width we move those limits for you. Enemies keep theirs, so they still show up where and when they did in the
arcade.

6 and XX were made for bigger screens, but the idea is the same: draw the background and the characters that the game leaves
out because they're off its 4:3 screen.

### 60fps

The Neo Geo's screen refreshes about 59 times a second, but Metal Slug mostly moves things on every second refresh. With
60fps on, we keep the last two pictures' worth of sprites and backgrounds, match them up, and draw one more picture with
everything halfway between.

The game never sees that picture. Its logic, timing and difficulty stay as they were. It costs one picture of delay, about
17 milliseconds. If the extra picture isn't ready in time, or the match looks wrong, we show the game's own picture instead.

### How close to the arcade?

**Closest to the arcade:** Play area Original and Speed Arcade. We don't claim that it is exact.

## Roadmap

**Next updates**

- **A speedrun timer** (requested here) that starts and stops with the game. We're working on this one now.
- **A boss health bar**, which is off unless you turn it on.
- **Boss Rush**
- **Pictures of the starting places** in Pick a mission, so you see where you'll begin.

**Planned for 1.1**

- **One shared engine for 1 to 5 and X:** you won't see it, but new features and fixes reach all of them at once. The next
  two build on it.
- **Online play** with rollback netcode
- **Close to arcade-perfect, 1 to 5 and X:** with every setting on arcade original, we'll compare the games side by side with
  the Neo Geo core for MiSTer and work through the differences we find.

**Planned, no date yet**

- **Mac version**, for Apple silicon first, then Intel
- **Linux on ARM and Android**
- **CRT output:** for real CRT screens, at the games' own resolution and refresh rate, the way Switchres does it in
  GroovyMAME.
- **Better 4:3 support for Metal Slug XX:** on a 4:3 screen, the missions will fill it. The menus were made for
  widescreen, so they'll still be shown whole, with black bars above and below.
- **90 and 120fps**, once 60fps is no longer experimental.
- **A low-latency option for 60fps:** we'll explore predicting the extra frames instead of waiting for the game's next
  one. That would cut the added delay, but a guessed frame can be slightly off when something turns or stops.
- **Less slowdown through optimized game code:** we'll look into rewriting the slow parts of the games, as another way to
  get rid of the slowdown. Only if you can still switch back to the original speed.

**Ideas, no promises**

- **Character select across all the games** (requested here): play as characters from the other games.
  The hard part is the missing artwork, such as vehicles, weapons and being turned into a mummy or a zombie.
- **4-player mode:** the original games are built for two, so this one needs a lot of work inside each game.
- **Content from the home versions** that the arcade games don't have, such as Combat School. You'd need your own copy of
  those versions too.
- **Cut content:** some games, such as Metal Slug 5, are said to have unused parts left in their files. We'd like to see
  what's there and whether any of it can be brought back.
- **Metal Slug 7,** the Nintendo DS game that XX is based on. You'd need your own copy.
- **Custom levels** for the Neo Geo games.

Missing something? Suggest it in Issues.

## Repository layout

| Path | Contents |
| --- | --- |
| `games12/` | Metal Slug 1, 2, 2 Turbo and X |
| `games345/` | Metal Slug 3, 4 and 5 |
| `ms6/` | our part of Metal Slug 6, and our changes to Flycast |
| `msxx/` | our part of Metal Slug XX, and our changes to ReXGlue |
| `shared/` | what the games share: menu, shaders, recording, training, wide picture |
| `launcher/` | the launcher, and `slug-go`, which starts the games |
| `lib/` | other people's code, with our changes in it |
| `ready/`, `tools/`, `tests/` | building and checking |
| `docs/` | building instructions |

## Common questions

**GunRun doesn't find my ROMs.** Check the names against the list, and don't unpack or rename the zips. The Neo
Geo games also need `neogeo.zip` in the same folder. If a set is there but incomplete, GunRun tells you what is missing.
docs/ROMS.md lists the files that belong in each zip.

**Can you tell me where to get the ROMs?** No, sorry. Please don't ask for them in Issues either.

**Windows warns me about the program.** That's because it isn't signed. If you got it from this page, choose More info, then
Run anyway.

**Where are my saves?** In the folder `user`, next to the program, together with your settings. To move to another computer,
take the whole GunRun folder with you.

**Can I play it like the original?** Yes. Set the screen shape to 4:3 and the speed to Arcade.

**Why do some enemies pop in at the sides?** They appear exactly when they do in the arcade, and the wide picture lets you see
it happen. Drawing them earlier would show you enemies you can't hit yet.

**Why not wait for the Metal Slug Ultimate Collection?** We're looking forward to it too, and if you like these games, it's
worth buying. [SNK has announced it for 2027](https://www.snk-corp.co.jp/us/games/metalslug_ultimate_collection/), with quick
save, rewind and online rankings among other things. What we haven't seen announced is what GunRun is about: real widescreen,
60fps, HDR and options for less input lag. Once it's out, we'd like to bring as much of that to the collection as we can, if
it turns out to be possible.

**Why is 60fps off?** It's still experimental and adds about 17 ms of delay. Turn it on under Display and see if you like it.

## Building it

If you just want to play, get the finished download. You don't have to build anything.

The steps below build the launcher and the small program that starts the games. The games' translated code comes from the ROMs
and isn't published, but for 1 to 5 and X you can make it yourself from your own ROMs:
docs/BUILDING.md has the steps.

### Windows

1. Install [Git](https://git-scm.com) and [Python](https://www.python.org) 3.12 or newer. Make a new folder and open
   PowerShell in it.
2. Get GunRun and the compiler, llvm-mingw. The compiler has to end up beside the
   `GunRun` folder:

   ```powershell
   git clone https://github.com/deaconblue5/GunRun.git
   curl.exe -LO https://github.com/mstorsjo/llvm-mingw/releases/download/20250613/llvm-mingw-20250613-ucrt-x86_64.zip
   tar -xf llvm-mingw-20250613-ucrt-x86_64.zip
   ```

3. Get SDL3 and zlib, and put them into a second folder named `slug-private`:

   ```powershell
   curl.exe -LO https://github.com/libsdl-org/SDL/releases/download/release-3.4.16/SDL3-devel-3.4.16-mingw.zip
   curl.exe -LO https://github.com/madler/zlib/releases/download/v1.3.1/zlib131.zip
   tar -xf SDL3-devel-3.4.16-mingw.zip
   tar -xf zlib131.zip
   mkdir slug-private/sdk/zlib
   Copy-Item -Recurse SDL3-3.4.16/x86_64-w64-mingw32 slug-private/sdk/SDL3
   $env:PATH = "$PWD\llvm-mingw-20250613-ucrt-x86_64\bin;$env:PATH"
   mingw32-make -C zlib-1.3.1 -f win32/Makefile.gcc libz.a
   Copy-Item zlib-1.3.1/libz.a slug-private/sdk/zlib
   ```

4. Build:

   ```powershell
   cd GunRun
   python launcher/build.py
   ```

`GunRun.exe` and `slug-go.exe` are now in `slug-private/out`. To try them, put `GunRun.exe` into an unpacked GunRun download in
place of the one there. `slug-go.exe` is the program behind `mslug.exe`, `mslug2.exe` and so on.

### Linux x86-64 and Steam Deck

On a Steam Deck, switch to Desktop Mode and open Konsole. You need Git, Python 3.12 or newer and about 6 GB of free space.
Everything stays in the folder you start in, and nothing is installed into the system.

1. Get GunRun and the compiler:

   ```bash
   git clone https://github.com/deaconblue5/GunRun.git
   curl -LO https://github.com/mstorsjo/llvm-mingw/releases/download/20250613/llvm-mingw-20250613-ucrt-ubuntu-22.04-x86_64.tar.xz
   tar -xf llvm-mingw-20250613-ucrt-ubuntu-22.04-x86_64.tar.xz
   ```

2. Get the libraries of Steam Runtime 3 "sniper" (1.2 GB). SDL and zlib are in there:

   ```bash
   curl -L -o sniper.tar.gz "https://repo.steampowered.com/steamrt3/images/3.0.20261110.268881/com.valvesoftware.SteamRuntime.Sdk-amd64,i386-sniper-sysroot.tar.gz"
   mkdir -p linux-sdk/sniper slug-private
   tar -xf sniper.tar.gz -C linux-sdk/sniper
   ```

3. Build:

   ```bash
   export SLUG_TARGET=linux
   export SLUG_LLVM="$PWD/llvm-mingw-20250613-ucrt-ubuntu-22.04-x86_64/bin"
   export SLUG_SYSROOT="$PWD/linux-sdk/sniper"
   cd GunRun
   python3 launcher/build.py
   ```

`gunrun` and `slug-go` are now in `slug-private/linux/out`. To try them, put `gunrun` into an unpacked GunRun download in place
of the one there, and start `gunrun.sh`.

Our own Linux programs are made on Windows with the same scripts and the same libraries. We haven't tried these steps on a
Linux machine yet, so please tell us if one of them doesn't work.

## How it's made

GunRun is made by deaconblue5, with the help of AI coding tools. New builds are compared with earlier ones on recorded runs, picture by picture and
with the game's memory, so that an option that is off changes nothing.

## Credits

GunRun stands on other people's work:

- neogecomp, cps2recomp and
  recomp-common by Tommy McLeroy: the base of 3, 4 and 5, of the launcher
  and of all the menus
- neogeorecomp by sp00nznet, and
  Danilo P. da Silva's version of it, which we started from: the
  base of 1, 2 and X
- Flycast by flyinghead and its contributors, and
  Dolphin Blue - Recomp by PocketLucho: the base of 6
- [ner0](https://forums.libretro.com/t/flycast-atomiswave-service-button-transparant-character/25088) on the Libretro
  forums: found the hidden red blood setting of 6
- ReXGlue by Tom Clay, which comes from [Xenia](https://xenia.jp), and
  FluffyQuack's Metal Slug XX port: the base of XX
- [MAME](https://www.mamedev.org), Neo Geo Launcher and the MiSTer cores:
  how the machines work
- Musashi, z80 and
  ymfm: the processors and the sound chip
- librashader and RetroArch's
  slang-shaders
- [SDL](https://www.libsdl.org), Dear ImGui, [Inter](https://rsms.me/inter/),
  stb, FAAC,
  minih264, minimp4,
  Switchres, FFmpeg, libmspack, zlib and the LZMA SDK

The details and licence texts are in THIRD_PARTY_NOTICES.md and beside each project's code.

Metal Slug is a trademark of SNK. This project is not affiliated with or endorsed by SNK, Sega or anyone else who owns the
games.

## License

Our own code is under the GNU GPL, version 3. Code from other projects keeps its own licence: see the notices,
ms6/README.md and msxx/README.md. The licence covers the code here, not the games.
