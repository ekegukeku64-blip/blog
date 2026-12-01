---
title: "antfu/img-auto-parallax"
owner: "antfu"
name: "img-auto-parallax"
fullName: "antfu/img-auto-parallax"
description: "An <img> drop-in WebComponent that brings any photo to life with depth and parallax effects, right on the device."
sourceUrl: "https://github.com/antfu/img-auto-parallax"
stars: 369
forks: 9
language: "TypeScript"
topics: ["depth-estimation", "photo-gallery", "vgpu", "webcomponents", "webgl", "webgpu"]
license: "MIT"
homepage: "https://img-auto-parallax.vercel.app"
defaultBranch: "main"
snapshotDate: "2026-12-01"
pushedAt: "2026-12-01T09:25:37Z"
---

> 本页保存的是公开项目资料快照，阅读过程不需要连接 GitHub。

# img-auto-parallax

An `` drop-in WebComponent that brings any photo to life with depth and parallax effects, right on the device.

[*图片：img-auto-parallax: a plain image beside the same photo with depth and parallax*](https://img-auto-parallax.vercel.app)

**[Documentation & playground →](https://img-auto-parallax.vercel.app)** · **[Watch the intro video ▶](https://img-auto-parallax.vercel.app/intro.mp4)**

```sh
pnpm add img-auto-parallax
```

```ts
import 'img-auto-parallax/define'
```

```html

```

Powered by [vgpu](https://vgpu.sh) by Vercel.

## Requirements

- **HTTPS**: WebGPU (and motion events) only exist in secure contexts. Serve over `https://`, or `localhost` in development; otherwise images stay plain.
- **Gyro permission**: iOS Safari asks before sharing device motion, and only from a user gesture. A tap on an image asks automatically; to ask yourself, use `getGyroPermission()` and `requestGyroPermission()` from a click handler.

## Development

```sh
pnpm install
pnpm dev        # docs + playground, using the library source
pnpm run ci     # lint, typecheck, knip, build, test
```

## Sponsors


  
    
  


## License

MIT. 

The bundled model is Apache-2.0, see `models/NOTICE.md`.
