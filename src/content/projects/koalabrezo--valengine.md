---
title: "koalabrezo/ValEngine"
owner: "koalabrezo"
name: "ValEngine"
fullName: "koalabrezo/ValEngine"
description: "Free, open-source, fan-made VALORANT trainer with its own engine."
sourceUrl: "https://github.com/koalabrezo/ValEngine"
stars: 896
forks: 265
language: "C++"
topics: []
license: "GPL-3.0"
defaultBranch: "main"
snapshotDate: "2027-01-02"
pushedAt: "2027-01-02T05:40:05Z"
---

> 本页保存的是公开项目资料快照，阅读过程不需要连接 GitHub。

# ValEngine

简体中文

An aim and skins trainer for Windows, with the feel, weapons and look of VALORANT, on its own engine in C++ and Direct3D 11.

*图片：Version*
*图片：Downloads*
*图片：Check*
*图片：License*

**Download**


Models, sounds and stats are read from the game installed on your computer. The game itself is never changed or opened, and nothing of
it is distributed here.

ValEngine is a free project made by fans. It is not affiliated with Riot Games nor endorsed by it. VALORANT and everything read from it belong to
Riot Games.

## Play

You need 64-bit Windows 10 or 11 and VALORANT installed.

1. Download the `.zip` of the latest release and extract it to a folder of its own.
2. Copy `.env.example` to `.env` and fill in the key of the installed game version. Put its type mappings in `local/valorant.usmap`. This project does not
   provide either, and some game updates change them.
3. Open `ValEngine.exe`.

The first time, the game reads the maps, the weapons and the sounds from your VALORANT before it opens, which takes a few
minutes: the screen shows what is being read and what went wrong, if anything. The agents, the voices and the banners keep being read
while you play, with a line in the chat until they are ready.

### Updates

When the game opens it asks GitHub whether there is a new version, and says so in the main menu and in the Esc menu. Nothing is downloaded or installed
until you press **Update**: then it is downloaded, checked and opened in the place of the old one. Your settings, drills, songs, chosen skins, key and
mappings stay as they are, and if the new version does not open, the previous one comes back.

What is read from VALORANT is not read all over again: each version knows which of those files it changed, and only these are read again, while
you play with the ones you had.

The application is not signed, so Windows may warn about it. To know that a file came from here, compare its SHA-256 with the one of the release, in
PowerShell:

```powershell
Get-FileHash ValEngine-*.zip
```

Releases are built by GitHub from the code of this repository. With the [GitHub CLI](https://cli.github.com), this checks it:

```powershell
gh attestation verify  --repo koalabrezo/ValEngine
```

## In the game

ValEngine starts in English. To use Brazilian Portuguese, Spanish, French or Simplified Chinese, choose
**General → Language**. The change is immediate and is saved on exit. What is not translated yet shows in English:
anyone can complete a language or add one.
See Testing for font support and language checks.

To try the interface without game files, run `play\ValEngine.exe --preview`. Press Esc to move between the settings
and the built-in room. This mode uses a separate settings file and has no weapons, skins, bots or imported maps.

In **Collection**, open a weapon or Melee and type part of a skin or variant name. With Simplified Chinese text
installed in VALORANT, either UI language accepts Chinese characters, English, pinyin and initials. Combine terms
with spaces to find a specific colour. Search only changes the preview. Equip or double-click to change the loadout.

Extra labels are read locally in the background. The original name stays available when a translation is missing.
Pinyin is optional and uses the transliterator supplied by Windows ICU in the reader.

B opens the buy menu, which changes the weapon and lets you keep walking, and Esc the menu with everything else: the match, the Collection, where the
skins are chosen, and the settings. The chat, on the left, says what is being read, how each round went and what went
wrong; Enter opens it, with everything said so far, and the mouse wheel scrolls it. With "Show Chat" or
"Show HUD" off no message comes up, but Enter still opens it. `data/chat.log` keeps all of it.

In the rhythm mode you shoot orbs that follow a music video. The menu creates a song from any MP4 and opens its editor; the songs
are saved in `beatmaps/`, and the ones put there by hand show up in the list (file format).

Ascent comes with the first reading. The other maps of the game are in the main menu too: choose one and press "Add map" to read it from your VALORANT.

A map also has a deathmatch: you against 13 bots, each one for itself, until somebody gets to the number of kills you choose (40, as in the game).
The rank you choose says how well the bots fight and which weapons they bring. Ammo runs out: a kill gives some back, and
whoever dies leaves a pack on the floor that fills your life and ammo.

A map has drills: rounds in one part of it, which the main menu lists by side, attack or defense, and by bomb site. F5 starts one again.

You make them yourself: choose "Walk the map" in the main menu, and in the Match page of the Esc menu open the editor. There you fly over the map, click where each bot may be, and say its weapon, where it
looks and where it comes out. Each round draws some of those places and ends when you clear them, die or run out of time. In a defense
drill the bots come to you instead: you draw the path of each one, and they keep coming, a few at once and always at the same pace,
until you leave.

Any of them can have the spike already planted: point at a bomb site and press G in the editor, and say in the menu how long until it
explodes. In an attack drill it is yours, and they come to defuse it; in a defense drill it is theirs, and only defusing it (hold 4) wins.

Some pieces of a map move or break, as in the game: on Ascent, the doors of A and B start open and F at their switch ("Use Object" in the
Controls page) closes and opens them, bullets turn them red and then destroy them, and the plates in mid and the glass of A break. Each round puts everything back.

You play as Jett in every mode but the rhythm one: smoke (C, hold to bend it), Updraft (Q), Tailwind (E, then E again to dash) and
Blade Storm (X, left button for one knife, right button for all of them), and holding the jump key glides. The keys are in the Controls
page. Smokes also hide you from the bots.

### Want to change something? Make a mod

You do not need a fork or a pull request to have the game your way. A mod is a folder with a small text file of code, which the game runs as
soon as you save it: weapons, damage, bullets, bots, movement, solid blocks, models, sounds, windows and whole training modes. Open MODS in the
menu and press CREATE, or read the documentation. To share one, send its folder. Pull requests are for what everyone should have.

### Planned

- **Horde, as a drill.** Enemies that come from every side, without end, used to be a mode of its own. It was removed because it is not
  worth a whole mode: it is planned to come back as a drill, next to the others.

## Build

You need Git, Visual Studio with C++ and the .NET 10 SDK, besides the `.env` of "Play".

```powershell
git clone https://github.com/koalabrezo/ValEngine.git
cd ValEngine
powershell -ExecutionPolicy Bypass -File tools/dev.ps1 setup
powershell -ExecutionPolicy Bypass -File tools/dev.ps1 build
```

Then open `ValEngine.exe`, which the build leaves in the folder of the project. `dev.ps1 package` makes the same `.zip` of a release, in `build/package`.

## Structure

- `src/engine`: video, sound, collision and files
- `src/game`: player, weapons, bots, maps and modes
- `src/app`: window, menus and the main loop
- `tools/extractor`: reads the game files into `data/`
- `tests`: automatic tests

See Architecture to change or add something, and Testing to check it. The game can stay
open meanwhile: what is played and what is worked on are separate copies.

Nothing read from the game goes into this repository: not the key, the mappings, or anything in `data/`. The only numbers of it here are
the table of the weapons that the tests use, `tests/weapon_stats.txt`. `tools/check_clean.ps1` looks for what must not be published, and GitHub
runs it on every change.

## Helping

Problems and ideas go in Issues, and changes in a pull request. Never send a key, a mappings file or anything
extracted from the game, not even in an issue.

To translate the interface you do not need to know how to program, nor to build anything: Translating shows how to do it in the
browser. Each language has a list of what is missing, and a language that is not there can be added.

## License

GNU GPL 3.0. What it uses from others is in THIRD_PARTY.md.
