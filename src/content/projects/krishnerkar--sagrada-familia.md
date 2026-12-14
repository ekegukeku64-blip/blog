---
title: "krishnerkar/sagrada-familia"
owner: "krishnerkar"
name: "sagrada-familia"
fullName: "krishnerkar/sagrada-familia"
description: "Casa de Llum · 144 years of the Sagrada Família in two minutes. Blender scenes, film, code and historical research, frame by frame."
sourceUrl: "https://github.com/krishnerkar/sagrada-familia"
stars: 112
forks: 14
language: "Python"
topics: ["animation", "architectural-visualization", "architecture", "barcelona", "blender", "blender-python", "cycles", "filmmaking"]
license: "未标注"
homepage: "https://sagrada.krish.sh/"
defaultBranch: "main"
snapshotDate: "2026-12-14"
pushedAt: "2026-12-13T09:22:45Z"
---

> 本页保存的是公开项目资料快照，阅读过程不需要连接 GitHub。

[*图片：Sagrada Família · Casa de Llum · 1882–2026*](https://sagrada.krish.sh/)

# Sagrada Família · Casa de Llum

**144 years of construction in two minutes.** A stone settles into a bed of lime. Beyond the worksite, fields give way to the blocks of Barcelona’s Eixample. By the time the final section of the cross swings into place, the city fills the horizon.

[**Watch the film**](https://sagrada.krish.sh/watch) &nbsp; · &nbsp; **Download 4K** &nbsp; · &nbsp; **Open a Blender scene** &nbsp; · &nbsp; **12 camera pairs** &nbsp; · &nbsp; **Downloads**

*Blender 4.5 LTS · Cycles · 3840 × 2160 · 24 fps · 17 sequences · 2,880 frames*

Music by [Scott Buckley](https://www.scottbuckley.com.au/) · [The Miracle of Flight](https://www.scottbuckley.com.au/library/the-miracle-of-flight/), edited and mixed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Full credits

## The last lift

At [**01:36:09**](https://sagrada.krish.sh/watch?frame=2314), the upper section is still suspended. Look at the guide lines leading back to the scaffold. The crew, platform and load each have their own timing.

| Film frame | Same camera in Blender |
|:---|:---|
| *图片：The last lift in the finished film* | *图片：The last lift in the original Blender scene* |

Open all 15 riggers in Blender · Mesh counts and sources · [Inspect the people and the basilica](https://sagrada.krish.sh/#geometry)

Follow the section geometry, the scaffold and crew animation, the camera record and the Cycles exposure. Download this camera study.

## Explore the build

| | |
|:---|:---|
| *图片：The Nativity façade behind timber scaffolds* | *图片：A view through the crossing vaults* |
| **Timber and stone** · From the cart to the towers | **Looking up** · The camera enters the nave |
| *图片：The city around the basilica at first light* | *图片：The June celebration reflected in the pond* |
| **The Eixample** · The changing neighbourhood | **Across the water** · A view from Plaça de Gaudí |

- **[Interactive film](https://sagrada.krish.sh/)** — Compare the 12 cameras, inspect the 2022 LiDAR survey and browse 132 historical and modern references. Run the website locally.
- **Blender files** — Explore 19 camera studies, starting with the 17 MB apse. Download the Blender edit with its media to work with the full two-minute timeline.
- **Production code** — A shot-by-shot route through the geometry, construction, character movement, Cycles lighting, compositing and sound.
- **Evidence** — Matched views, source catalogues, measured sections, camera registrations, render records and file hashes.
- **The changing worksite** — Photographs, surveys and design drawings, with notes on conflicting dates.

## Find any frame

From the repository root, run these commands with Python 3. No packages or cloud account are required.

```sh
python3 tools/frame.py 01:36:09
python3 tools/frame.py --verify
```

The first command maps edit frame **2,314** to animation frame **1293.45863** in `CreuX`. The second checks every principal exposure against the edit index, cut list and render logs. The timecode format is minutes, seconds and frames. The edit starts at frame 1.

## From the archive

*图片：Historical contact sheet of the Sagrada Família*

Four reference plates · Source credits · Photographic registration · 2022 LiDAR survey

This is an independent animated reconstruction. The year counter interpolates between milestones. Individual workers, construction choreography, weather and street life are dramatised. At **01:43:16** the film enters an imagined future. The finished Glory façade and skyline are an architectural interpretation.

The [original 4K file on Drive](https://drive.google.com/file/d/1bCx9wBAwwn1btqdrE0ou9vik3wVD8w1W/view) is also available to download.

The public studies preserve editable geometry and camera positions. The timeline carries the finished pictures and sound. A full rerender needs additional working sets, textures, licensed models and local dependencies. Source material retains its own terms. See credits and rights.
