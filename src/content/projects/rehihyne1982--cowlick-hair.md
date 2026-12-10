---
title: "rehihyne1982/cowlick-hair"
owner: "rehihyne1982"
name: "cowlick-hair"
fullName: "rehihyne1982/cowlick-hair"
description: "Hair and fur grooming add-on for Blender: apply 48 hairstyle and fur presets, comb hair guides, add clumping and flyaways, and finish with a ready Principled Hair shader and color presets."
sourceUrl: "https://github.com/rehihyne1982/cowlick-hair"
stars: 147
forks: 1
language: "未知"
topics: ["3d-hair", "blender", "blender-addon", "blender-extension", "blender-fur", "blender-hair", "character-art", "character-creation"]
license: "GPL-3.0"
defaultBranch: "main"
snapshotDate: "2026-12-10"
pushedAt: "2026-12-10T14:00:36Z"
---

> 本页保存的是公开项目资料快照，阅读过程不需要连接 GitHub。

Cowlick

Cowlick Hair: groom, style and shade hair and fur in Blender, from guides to clumping, in one sidebar tab.
A Blender hair addon built around Hair Curves. Pick a hairstyle preset, adjust density, length, waves and curls, comb your hair guides, add clumping and flyaways, switch to fur for creatures and plush toys, and finish with a ready Principled Hair shader. It is a fast hair grooming tool for character artists, game artists and anyone who needs believable hair in Cycles or EEVEE without building a node tree by hand.


Install ·
What it does ·
Features ·
Screenshots ·
First hairstyle ·
Panel reference ·
FAQ ·
How it works


---

## Install and create

1. Download `cowlick.zip` from Releases.
2. In Blender, open **Edit → Preferences → Get Extensions → menu (˅) → Install from Disk**.
3. Select the ZIP (do not unzip it), enable **Cowlick**, then open **3D Viewport → N → Cowlick**.
4. Select your head or body mesh, open **Groom Target**, choose a scalp region and click **Create Hair**.
5. Open **Style**, pick a preset such as **Long Wavy** and click **Apply Preset**.

The release bundle targets Windows x64 with Blender 4.2 or later. Keep the viewport in Material Preview or Rendered mode if you want to see hair color while you work; the strand preview stays fast in Solid mode too.

---

## What Cowlick does

Hair is the part of a character that usually eats the most time. You need guides that flow in the right direction, children that fill the volume, clumps so the strands do not look like spaghetti, a few flyaways to break the perfect silhouette, and a shader that does not turn into a plastic helmet. Then the art director asks for a shorter cut.

Cowlick turns that routine into a handful of controls inside Blender:

- **Start from a style.** A library of 48 hairstyle and fur presets covers long, medium, short, curly, coily, fur and pelts, and facial hair. Apply one, then change anything.
- **Control the volume.** Set guide count, children per guide, length, length variation and root and tip thickness. The strand count is always visible in the panel header.
- **Shape the flow.** Gravity, wave amount, wave frequency, curl radius and spread from the scalp give you everything from stick-straight hair to tight ringlets.
- **Comb the guides.** Edit guide curves with comb, smooth and straighten brushes, mirror across X, set a part line and choose how children interpolate between guides.
- **Clump and break up.** Clumping with count, size, shape, tip spread and noise, plus flyaway strands with their own length and direction.
- **Switch to fur.** The same engine grows short dense coats on creatures, plush toys and props, with grain direction, undercoat and clumps.
- **Shade it right.** A Principled Hair shader with direct color, melanin and absorption modes, root and tip colors, strand variation, roughness and coat, plus one-click color presets.

Everything is stored as normal Blender Hair Curves with a modifier stack, so you can still sculpt, cut and edit the result with the native curves tools whenever you like.

---

## Who it is for

- **Character artists** who need a believable haircut for a portrait, a stylized hero or a game character.
- **Game and real-time artists** who want controllable strand counts and clean guides before they convert hair to cards or meshes.
- **Animators and motion designers** who need a quick hairstyle for a shot and cannot spend a week on groom.
- **Product and toy artists** who need fur on a plush animal, a rug or a stylized creature.
- **Beginners** who want to learn how guides, children and clumping fit together by playing with live sliders.

---

## Features

### Hair setup
- Choose a scalp mesh and limit hair to a vertex group region.
- Create a dedicated Hair Curves object that follows the scalp through surface deform.
- Duplicate a groom to try a variation without losing the original.

### Style library
- 48 presets in 7 categories with live preview thumbnails and search.
- Save your own groom as a preset, keep it in My Presets and reuse it on other characters.
- Apply a preset while keeping your guide edits or your hair color.

### Density, length and shape
- Guide count and children per guide with a live strand counter.
- Length and length variation in centimeters, root and tip thickness in millimeters.
- Gravity, wave amount, wave frequency, curl radius and spread from scalp.

### Guides
- Comb, smooth and straighten tools with radius and strength, mirror X and root pinning.
- Part line with offset, flow strength and comb-along-flow.
- Interpolation methods: Nearest, Weighted and Smooth, with a configurable number of guides per strand.

### Clumping and flyaways
- Clump amount, count, size, shape (tip heavy, even, root heavy), tip spread, root hold and noise.
- Flyaway strands with amount, length boost and random direction.
- Per-clump color shift and thickness variation.
- Bake clumps into real curves when you want to continue by hand.

### Fur
- Plush, short coat and long pelt presets.
- Density up to hundreds of thousands of strands, grain by normal, brush or axis.
- Undercoat layer, clump amount and clump count.

### Hair shader
- Principled Hair with direct color, melanin and absorption parametrization.
- Root and tip colors, strand variation, root-to-tip fade, roughness, radial roughness, coat and IOR.
- Five one-click color presets: blonde, ginger, jet black, silver and chestnut.

---

## Screenshots


Hair Setup: create hair on a scalp region, apply a style and tune density, length and shape.


Style Library: 48 presets with thumbnails, categories, search and favorites.


Guides: comb, smooth and mirror guide curves, set a part line and choose how children interpolate.


Clumping: the same groom at clump 0.05 and clump 0.90, with flyaways and strand variation.


Fur: a plush coat with grain, clumps and undercoat on a stylized animal.


Hair Shader: color presets, root and tip colors and surface controls.

---

## Your first hairstyle

1. Select a character head or bust and open **N → Cowlick**.
2. In **Groom Target** set **Scalp Mesh** and **Region**, then click **Create Hair**.
3. In **Style**, choose **Long Wavy** and click **Apply Preset**. You get about 40,000 strands from 900 guides.
4. Open **Guides**, switch **Mode** to **Comb**, and brush the hair away from the face. Turn on **Mirror X** to work on both sides at once.
5. Open **Clumping** and raise **Clump Amount** to around 0.6 for natural locks. Add 3 to 5 percent flyaways to soften the outline.
6. Open **Hair Shader**, pick **Chestnut** or **Ginger** and click **Apply Color**.
7. Switch the viewport to Rendered or press F12 to render with Cycles.

If you want to continue by hand, use **Bake Clumps** and keep working with the native Curves sculpt tools.

---

## Panel reference

| Section | What it controls |
| --- | --- |
| Groom Target | Scalp mesh, region vertex group, hair object, surface deform, Create Hair and Duplicate. |
| Style | Preset, Apply Preset, Save as Preset, keep guide edits and keep color options. |
| Density and Length | Guides, children per guide, length, length variation, root and tip thickness. |
| Shape | Gravity, wave amount and frequency, curl radius, spread from scalp. |
| Guides | Mode (View, Edit, Comb), brush radius and strength, mirror, part line, interpolation. |
| Clumping | Clump amount, count, size, shape, tip spread, root hold, noise, flyaways, variation, Bake Clumps. |
| Fur | Fur preset, density, coat length, grain direction, undercoat, clumps. |
| Hair Shader | Color presets, shader model, color mode, root and tip color, strand variation, roughness, coat. |

---

## Style presets

| Category | Examples |
| --- | --- |
| Long | Long Wavy, Long Straight, Beach Waves, Layered Long, Side Part Long |
| Medium | Soft Bob, Lob, Shoulder Flip, Shag |
| Short | Short Crop, Pixie, Side Swept, Undercut Top |
| Curly and Coily | Loose Curls, Tight Ringlets, Coily Puff, Wavy Curls |
| Fur and Pelts | Plush Fox Fur, Short Cat Coat, Long Dog Coat, Rabbit Fluff |
| Facial Hair | Light Stubble, Short Beard, Full Beard |

---

## FAQ

**Which Blender versions are supported?**
Blender 4.2 or later. The add-on installs as an extension from a ZIP through Install from Disk.

**Does it work with Cycles and EEVEE?**
Yes. The hair shader uses Principled Hair for Cycles, and a simplified strand-friendly version is used automatically in EEVEE.

**Can I keep editing the hair after applying a preset?**
Yes. Hair is stored as native Hair Curves with a modifier stack. You can sculpt, cut and edit it with the normal curves tools at any time.

**How many strands can I use?**
That depends on your computer. A typical head works well with 30,000 to 60,000 strands. Lower the viewport display percentage for heavy scenes.

**Can I use it for fur and animals?**
Yes. The Fur section grows short dense coats with grain, clumps and undercoat. Use the same Groom Target panel and pick the whole mesh as the region.

**Can I use it for game characters?**
Yes. Keep the strand count low while you design, then convert the result to the format your pipeline needs.

**Does it need an internet connection?**
No. Everything runs locally inside Blender.

---

## How it works inside

- **Hair Curves.** Cowlick creates a Hair Curves object and writes guide and child strands as curves with a radius attribute for root-to-tip taper.
- **Guides and children.** Guides are generated from the scalp region with seeded random sampling. Children are placed around each guide, so edits to guides propagate to the full groom.
- **Style engine.** A preset is a small set of numbers: length, gravity, wave, curl, spread and clump. Strands are stepped from the root along the surface normal, bent by gravity, and pushed out of the scalp so they never cut through the head.
- **Clumping.** Children share their guide path at the root and move toward a per-clump offset at the tip, which is what produces visible locks. The tip spread slider controls how tight each clump is.
- **Shader.** The hair material uses Principled Hair with a color ramp driven by the strand intercept and a per-strand random value for subtle variation.
- **Library.** Presets are stored as small JSON files in the add-on folder, so you can save and share your own.

---

## Compatibility and limits

- Blender 4.2 or later, installed as an extension from ZIP via Install from Disk.
- Windows x64.
- Cycles and EEVEE; Principled Hair is a Cycles shader, so EEVEE uses an automatic simplified setup.
- Very high strand counts need a lot of memory. Use the display percentage setting while you groom.
- Hair dynamics and physics simulation are not included; Cowlick focuses on grooming and look development.

---

SEO keywords: blender hair addon, blender hair grooming, blender hair curves, blender hairstyle presets, blender fur generator, blender hair guides, blender hair clumping, blender hair shader, blender character hair, blender fur addon, blender extension hair, blender groom tool
