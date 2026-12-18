---
title: "kevintngo/handcraft"
owner: "kevintngo"
name: "handcraft"
fullName: "kevintngo/handcraft"
description: "64 hand animations for both hands at 60 fps. Preview and export in the browser, or use the Blender, glTF and Unreal Engine 5.9 libraries."
sourceUrl: "https://github.com/kevintngo/handcraft"
stars: 80
forks: 8
language: "JavaScript"
topics: []
license: "MIT"
homepage: "https://kevintngo.github.io/handcraft/"
defaultBranch: "main"
snapshotDate: "2026-12-18"
pushedAt: "2026-12-17T04:45:39Z"
---

> 本页保存的是公开项目资料快照，阅读过程不需要连接 GitHub。

[*图片：Handcraft — 64 hand animations for both hands at 60 fps*](https://kevintngo.github.io/handcraft/)

**[Open the 3D demo](https://kevintngo.github.io/handcraft/)** · Unreal Engine 5.9 · Blender · glTF

Handcraft gives you 64 hand motions at 60 fps. Each works on the left or right. Try [catching a rope](https://kevintngo.github.io/handcraft/#Line), [drawing with a stylus](https://kevintngo.github.io/handcraft/#Stylus), or [passing a ball](https://kevintngo.github.io/handcraft/#Toss).

### Keep the weight and contact

Choose **Export clip → Full interaction** for a self-contained GLB of the reference hands. The fingers tighten before a lift, the wrist yields under load and the pads flatten against the prop. The [case](https://kevintngo.github.io/handcraft/#Case) and [weighted bar](https://kevintngo.github.io/handcraft/#CarryBar) show the timing. Two-hand clips include both hands.

| Target | Start here |
| --- | --- |
| Blender 5.2 | Open Interactions.blend and press Play. Choose `HC_AdvanceLine_r` in the Action Editor for a two-hand pull. |
| Unreal Engine 5.9 | Copy the Handcraft plugin into your project. Preview **Interactions → Grips → HC_Line_r**. Setup |

The interaction rig includes 128 sided actions and the combined climbing recovery for both sides. Weight and prop response are baked into editable tracks. Fit them to your own character and prop dimensions before adding live physics.

### Layer a grip

Keep your character’s reach and use the finger tracks with an optional wrist layer. Choose **Finger layer** in the demo, open Handcraft.blend, or use hands.glb. Rig fitting runs locally in your browser.

Joint masks · Events · Object paths · Build and verify · MIT license · Notices
