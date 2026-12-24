---
title: "atharvamhaske/viral-hook-launch"
owner: "atharvamhaske"
name: "viral-hook-launch"
fullName: "atharvamhaske/viral-hook-launch"
description: "Agent skill: one website link in, a 7 second viral-style launch video out. Reads your logo, colour, fonts and screenshots, renders with Remotion."
sourceUrl: "https://github.com/atharvamhaske/viral-hook-launch"
stars: 114
forks: 6
language: "TypeScript"
topics: ["agent-skills", "claude-code", "launch-video", "motion-graphics", "remotion"]
license: "MIT"
homepage: "https://trymeadows.site"
defaultBranch: "main"
snapshotDate: "2026-12-24"
pushedAt: "2026-12-23T18:37:06Z"
---

> 本页保存的是公开项目资料快照，阅读过程不需要连接 GitHub。

# viral-hook-launch

An agent skill that turns one website link into a 7 second launch video.

The logo stays dead centre. Thirty scenes cut around it, very fast at first, then slower, until the name lands. The skill reads your name, logo, brand colour, fonts, headline and screenshots from the site.

| [Meadows](https://trymeadows.site) | [gofunc](https://gofunc.xyz) |
| --- | --- |
| *图片：Meadows launch video, in pink* | *图片：gofunc launch video, in blue* |
| Full quality | Full quality |

These two were made by hand first. The skill is the same film, rebuilt so it works for any site. Both are silent here because we don't own the sound they were cut to.

## Install

```bash
npx skills add atharvamhaske/viral-hook-launch
```

Or copy `skills/viral-hook-launch` into your agent's skills folder, for example `~/.claude/skills`.

## Use

> make a viral hook launch video for https://your-site.com

The agent reads the brand, writes the words from your own copy, renders the film and checks every scene. You get `out/hook.mp4`: 1920x1080, 60 fps, 7 seconds.

## Without an agent

Needs Node 22.18 or later. ffmpeg is only for the check sheet.

```bash
cp -R skills/viral-hook-launch/film my-hook && cd my-hook
npm install
npm run brand -- https://your-site.com
# edit the words in src/brand.json
npm run render
npm run sheet
```

## What it reads from the site

- Logo: from the navbar, else the site icon. It is recoloured to stay readable on light, dark and brand colour
- Colour: the strongest one on buttons, links and headings. The film uses only that, black and white
- Type: the headline and body fonts
- Screens: the real site on a phone and a laptop

It can guess wrong on unusual sites. Everything it found is in `src/brand.json`, so you can correct it.

## Good to know

- Sound: the film is silent until you add a file you have the rights to. The two examples were cut to other people's sound, so it is not included.
- Flashing: the first second cuts fast between light and dark, which can harm people sensitive to flashing. Say so when you post it.
- Only make films for products you own or work for. Logos, fonts and screenshots belong to their owners.
- It uses [Remotion](https://www.remotion.dev), which is free for individuals and small companies. Larger companies need [a licence](https://www.remotion.dev/license).

## Credits

The format comes from short launch films on X in December 2026: [Ribbon](https://x.com/abhijitwt/status/2135571391357542490) by abhijitwt, [Inboxjot](https://x.com/imarikchakma/status/2135067064008335592) by imarikchakma and Puffle by manasvitiwarii. The code and every scene here are our own.

The gofunc logo is based on the Go gopher by Renee French. Icons are from [Lucide](https://lucide.dev).

## Licence

MIT for the code. The Meadows and gofunc names, logos and artwork in `examples` are not covered.
