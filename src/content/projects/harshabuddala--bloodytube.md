---
title: "harshabuddala/bloodytube"
owner: "harshabuddala"
name: "bloodytube"
fullName: "harshabuddala/bloodytube"
description: "YouTube and YouTube Music in one small, fast app for Mac, Android and Linux. Written in Blood."
sourceUrl: "https://github.com/harshabuddala/bloodytube"
stars: 611
forks: 45
language: "Kotlin"
topics: ["android", "blood-lang", "linux", "macos", "music-player", "open-source", "video-player", "youtube"]
license: "MIT"
defaultBranch: "main"
snapshotDate: "2027-01-02"
pushedAt: "2027-01-01T18:22:24Z"
---

> 本页保存的是公开项目资料快照，阅读过程不需要连接 GitHub。

https://github.com/user-attachments/assets/b81a98ff-a4c3-4892-9982-f49cdd74d5ab

BloodyTube

YouTube and YouTube Music in one small, fast app.No browser, no Electron, and a lot of blood.


  
  
  
  


  Download for Android &nbsp;·&nbsp;
  Download for Mac &nbsp;·&nbsp;
  Build it yourself


*图片：BloodyTube on a laptop and a phone*

## What it does

| | |
| --- | --- |
| **Videos** | Home, search with filters, channels, playlists, comments, chapters, captions, speed and quality |
| **Shorts** | A full-height player with comments and description beside it |
| **Live streams** | Up to 1080p, with a bar to go back in time |
| **Music** | Your YouTube Music home, playlists and likes, with lyrics that follow the song |
| **Downloads** | Videos and songs kept on your device, in separate sections |
| **Picture in picture** | Keep watching in a corner while you do something else |
| **Sign in, or don't** | Works as a guest. Signed in, you get your own playlists and subscriptions |
| **Small** | The Mac download is about 7 MB and the Android one about 8 MB |

## Screenshots

*图片：The home page, floating in a dark studio*

| Watch | Now Playing |
| --- | --- |
| *图片：The video player with recommendations beside it* | *图片：A record turns beside the lyrics while sparks fly off the screen* |

| Music | Downloads |
| --- | --- |
| *图片：The music home page* | *图片：Videos kept on the computer, in playlists* |

*图片：Shorts, a playlist with its lyrics, and the command palette*

*图片：The Android app: search suggestions, results and search filters*

These pictures show the app's own screens, placed in a 3D studio. Their videos, covers, songs and names are samples made for this page.

## Install

### Android

1. On your phone, download BloodyTube.apk.
2. Open the file and allow the installation.

It needs Android 9 or newer on a 64-bit phone. After that the app tells you when a new version is out and installs it for you.

### Mac


1. Download BloodyTube.dmg and open it.
2. Drag **BloodyTube** onto **Applications**.
3. Open BloodyTube. The first time, macOS says it cannot check the app. Close that message.
4. Go to **System Settings → Privacy & Security**, scroll down, and press **Open Anyway** next to BloodyTube. You do this once.

It needs macOS 15 or newer on a Mac with Apple silicon.

**Why the warning?** Apple removes it only for developers who pay for a yearly membership, and this is a free project without one. If you would rather not trust a download, compare its checksum with the one on the release page, or build it from source.


### Linux

There is no ready-made download yet. Build it from source, which also covers the version for the terminal. Linux gets less testing than the other two.

## YouTube and Music side by side

*图片：The YouTube and Music switch, with blood running from one side to the other*

The Mac app opens on YouTube. The **YouTube | Music** switch at the top right, or `Y`, goes to the other side. Each side keeps its place, and a song plays on until you start a video. Going back to Music picks the song up where it stopped.

- Recommendations grow from what you watch here. History, likes, subscriptions and the autoplay choice stay on your computer, in `~/.config/bloodytube/youtube.json`.
- One sign in serves both sides. Signed in, the left column of the YouTube side lists your playlists and subscribed channels. `guide_rows` in `settings.json` sets how many show before "Show more".
- Signed in, likes and subscriptions are also sent to your account. What you watch here is not added to YouTube's own history.
- The gear on the picture holds speed, quality, captions, loop and autoplay. Hold `Space` or the mouse button on the picture to play at double speed; let go to return.
- Times in a description or a comment jump to that moment, and three or more of them in the description become chapters.
- A dislike is kept on your computer only.
- Live streams play up to 1080p. `LIVE` is red at the newest moment; drag the bar to go back as far as the channel allows, and press `LIVE` to return. They cannot be downloaded.

| Key | On a video |
| --- | --- |
| `Space` / `K` | Play / pause; hold `Space` for double speed |
| `←` / `→`, `J` / `L` | 5 or 10 seconds back / forward |
| `↑` / `↓`, `M` | Volume / mute |
| `0` to `9`, `Home` / `End` | Jump to that tenth, the start or the end |
| `Shift` `>` / `<` | Faster / slower |
| `C` | Captions |
| `N`, `Shift` `N` | Next video |
| `I` | Picture in picture |
| `T` / `F` | Theatre / full screen |
| `/` | Search |

### Settings

`~/.config/bloodytube/settings.json` is written on the first start and read on each one. It holds the keys, the window size, the tallest video to fetch (`tallest_video`), whether the video chip is used, and:

- `start_side`: `"youtube"` or `"music"`, the side the app opens on.
- `blood_effects`: `false` stops the dripping blood on the switch and the logo. It also stops with `low_memory` and with the Mac's Reduce Motion.
- `skip_seconds`: how far the left and right arrow keys jump, on both sides.
- `hover_previews`: `false` stops the short silent preview of the video under the pointer.
- `low_memory`: keeps fewer pictures and turns the previews off.
- `check_updates`: looks for a new version on GitHub. It works only in a build that includes the updater; the download here does not.

## Speed

Measured on an Apple M4 with `scripts/perf-desktop`, the middle of three runs:

| | |
| --- | --- |
| Start the app, draw the home page and save a picture of it | 103 ms |
| First sound of a song, from a server 40 ms away | 53 ms |
| Engine stopped after a skip or stop | 0.13 ms |
| Jump to another part of the song, from the same server | 122 ms |
| Memory while opening, at its highest | 116 MB |

The test uses local samples and a simulated sound device, so YouTube's response time and the delay of your speakers come on top.

## The audio engine

BloodyTube does not hand playback to a browser or a media player. Its engine is under 2,000 lines of C: FFmpeg decodes, and everything around it is written for streaming music.

- **Plays early, then reads ahead.** Sound starts while the song is still arriving. After that it keeps up to 2 MB ready, about a minute at Premium's 256 kbps.
- **Looks up the next song early**, so its address is ready when this one ends.
- **Survives a bad network.** A lost connection resumes at the exact byte with growing pauses between tries, while the music already loaded keeps playing.
- **Survives a lost speaker.** If the sound output fails, it opens the output again and replays from the last moment you heard.
- **Never waits for the network to obey.** Pause, skip and seek interrupt whatever it is doing.
- **Keeps honest time.** The clock subtracts the delay of your sound device, so lyrics match what you hear.

It plays straight to AudioToolbox on the Mac and PulseAudio or PipeWire on Linux. The tests break streams, stall servers and take sound devices away on purpose.

## Build from source

The Mac and Linux apps are written in [Blood](https://blood-lang.org) `0.0.29`. The Android app has its own interface in Kotlin and shares the Blood code that talks to YouTube.

### Mac

Install Blood, the Xcode Command Line Tools and FFmpeg (`brew install ffmpeg`), then:

```sh
blood build gui.main --opt 3 -o out/bloodytube-gui && ./out/bloodytube-gui
blood build bloodytube.main --opt 3 -o out/bloodytube && ./out/bloodytube
```

The first line is the desktop app, the second the terminal one. Signing in needs the packaged app: `scripts/package-macos` makes `out/BloodyTube.dmg`, the same installer as the download.

### Android

Install Blood, Android Studio and the Android NDK `27.1.12297006`, then:

```sh
cd android
./engine.sh
./gradlew :app:assembleRelease
```

The app lands in `android/app/build/outputs/apk/release`. It is signed with your own debug key, so remove the published app from your phone before you install yours.

### Linux

The dev container has everything needed:

```sh
devcontainer up --workspace-folder .
devcontainer exec --workspace-folder . blood build gui.main --opt 3 -o out/bloodytube-gui
devcontainer exec --workspace-folder . ./out/bloodytube-gui
```

Use `bloodytube.main` and `out/bloodytube` for the terminal version.

Signing in needs `bloodytube-signin` next to the desktop app, and a desktop session with a keyring, so run the app outside the container. Premium's 256 kbps streams need `bloodytube-unlock` next to it too:

```sh
sudo apt install python3-gi gir1.2-gtk-3.0 gir1.2-webkit2-4.1 gir1.2-secret-1
install -m 755 linux/bloodytube-signin linux/bloodytube-unlock out/
./out/bloodytube-gui
```

The package names are for Ubuntu and Debian. The session is kept in your keyring. Without `bloodytube-signin` the app opens as a guest.

If yt-dlp is installed, BloodyTube falls back to it for songs it cannot open itself.

### Try it offline

`--demo fixtures` opens either interface with sample data. `./out/bloodytube --search "clair de lune"` prints search results and exits.

## Keys

In the desktop app, `⌘` on a Mac is `Ctrl` on Linux:

| Key | Action |
| --- | --- |
| `⌘K` / `⌘L` | Command palette / search |
| `⌘1` / `⌘2` | Home / Liked Songs |
| `⌘[` / `⌘]` | Back / forward |
| `I` | Now Playing page |
| `Q` / `L` | Queue / lyrics drawer |

`Space`, `N`, `P`, `S`, `R`, `M`, `F` and `B` work as in the terminal:

| Key | Action |
| --- | --- |
| `Ctrl+K` | Command palette |
| `/` | Search YouTube Music |
| `j` / `k` or `↑` / `↓` | Move selection |
| `Enter` | Play the selected track, or open the selected playlist, album or artist |
| `Esc` | Close the search box or palette, or go back to Home |
| `Space` | Play / pause |
| `n` / `p` | Next / previous track |
| `←` / `→` | Seek ±5s |
| `+` / `-` / `m` | Volume ±5% / mute |
| `s` / `r` | Shuffle / repeat |
| `f` / `F` | Like current / selected track |
| `a` | Add selected track to queue |
| `1` / `3` | Home / Liked |
| `P` / `Q` / `L` | Now Playing / Queue / Lyrics drawer |
| `b` | Compact sidebar |
| `q` | Quit |

## Contributing

Bug reports, ideas and pull requests are welcome. Start with CONTRIBUTING.md, and see how the parts fit together. Please report security problems privately.

## Credits

BloodyTube is inspired by and built on **Bloodym**, the YouTube Music player by **Gustavo Quadri**. The audio engine, the music side and the blood come from there. Thank you, Gustavo.

It also stands on Blood, [FFmpeg](https://ffmpeg.org), smear, yt-dlp/ejs, and the fonts Geist and Grenze Gotisch. THIRD-PARTY.md has the full list with licenses.


## License

MIT: free to use, change and share, as long as the copyright notice stays.

## Not affiliated with YouTube

BloodyTube is an independent project. It is not made, endorsed or supported by YouTube or Google, and YouTube and YouTube Music are trademarks of Google LLC. It uses YouTube's private interfaces, which can change or stop working at any time. Using it may go against YouTube's terms of service, so decide for yourself. Download only what you have the right to keep, and support the people whose work you enjoy.
