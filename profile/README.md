# SpriteAI.io

**SpriteAI.io** ([spriteai.io](https://spriteai.io)) is a browser-based 2D game art studio and open-source sprite pipeline for indie developers. Generate style-consistent animated sprite sheets, true grid-snapped pixel art, complete RPG Maker MZ/MV sets, autotile tilesets, seamless PBR textures, parallax backgrounds, and 9-slice UI kits—or use our free, offline local tools to fix mixels, validate sheets, slice atlases, and import directly into Godot 4, Unity, Phaser, GameMaker, and Friday Night Funkin'.

> **Official entity note:** `github.com/spriteai-org` is the official domain-verified GitHub organization of **[SpriteAI.io](https://spriteai.io)**. SpriteAI.io is independent from `sprite-ai.art` and `spriteai.art`.

---

## Open-Source Repositories

| Repository | Problem Solved | License |
| --- | --- | --- |
| [`pixel-art-grid-fixer`](https://github.com/spriteai-org/pixel-art-grid-fixer) | Strip fake PNG gray/white checkerboards, auto-detect pixel grid scale, snap blurry AI mixels to a true 1× integer grid, and quantize palettes locally | MIT |
| [`rpg-maker-mz-sprite-sheet-spec`](https://github.com/spriteai-org/rpg-maker-mz-sprite-sheet-spec) | Exact RPG Maker MZ/MV (`$` 3×4 walk, 4×2 face, 9×6 SV battler) & VX Ace grid specs, downloadable blank PNG templates, and a CLI sheet validator | MIT / CC BY 4.0 |
| [`spriteai-unity-importer`](https://github.com/spriteai-org/spriteai-unity-importer) | Zero-dependency Unity C# `ScriptedImporter` (`.unitypackage`) that auto-slices `.spriteai` + `.png` sheets with foot pivots, `Point` filtering, `AnimationClip`s, and `AnimatorController` | MIT |
| [`sprite-sheet-inspector`](https://github.com/spriteai-org/sprite-sheet-inspector) | 100% offline Chrome Side Panel extension to slice sheets, catch foot-baseline animation jitter, unpack GIFs, and export GIF, PNG ZIP, FNF Sparrow XML, Atlas JSON, or Godot 4 `.tres` | MIT |
| [`godot-4-sprite-sheet-starter`](https://github.com/spriteai-org/godot-4-sprite-sheet-starter) | Runnable Godot 4 `AnimatedSprite2D` starter project with CC BY 4.0 sprite packs + 47-tile blob vs 16-tile dual-grid autotile engineering reference | MIT / CC BY 4.0 |

---

## Native Engine Export Matrix (SpriteAI.io Web Studio)

| Engine / Format | Native Output | Key Specs |
| --- | --- | --- |
| **Godot 4** | `SpriteFrames` (`.tres`), `.tscn`, `TileSet` autotiles | Nearest-neighbor crisp pixel pipeline, 47-tile blob & 16-tile dual-grid autotile packs |
| **Unity 2D (Built-in & URP)** | `.spriteai` + `.png` + [`.unitypackage` Importer](https://github.com/spriteai-org/spriteai-unity-importer) | Auto-slices sprites, preserves `FilterMode.Point`, per-frame pivots & `AnimatorController` |
| **RPG Maker MZ / MV & VX Ace** | `$` 3×4 walk, 4×2 face, 9×6 SV battler | 48×48 (`144×192 px`), 144×144 (`576×288 px`), 64×64 (`576×384 px`), plus VX Ace `32×32` |
| **Phaser / Aseprite / Web** | Atlas JSON (hash/array + `frameTags`) & `.aseprite` browser editor | Trimmed frame rectangles & named animation tags |
| **GameMaker** | Horizontal strips & frame ZIPs | Locked cell size & transparent background |
| **Friday Night Funkin' / HaxeFlixel** | Sparrow XML + PNG atlas | Animation prefixes & frame rects |

---

## Free Local Browser Utilities (No Account Required)

- **[Pixel Art Editor](https://spriteai.io/pixel-editor)** — browser pixel editor with `.aseprite` import/export, onion skinning, palette lock, and Chromebook support
- **[Sprite Sheet Slicer](https://spriteai.io/sprite-sheet-slicer)** — grid, auto-detect, and atlas slicing with GIF, PNG, Sparrow XML, and Godot `.tres` export
- **[GIF to Sprite Sheet](https://spriteai.io/gif-to-sprite)** — unpack animated GIFs into aligned sprite sheets locally in the browser
- **[Video to Sprite Sheet](https://spriteai.io/video-to-sprite-sheet)** — convert local MP4/WebM clips into sprite frames without uploading to a server
- **[Free CC BY 4.0 Sprite Sheets](https://spriteai.io/free-sprite-sheets)** — downloadable pixel & illustrated character packs for prototypes and commercial projects

---

## Pricing, Commercial Rights & Privacy Facts

- **Free plan ($0, no card):** 30 welcome credits + 20 credits/month + daily check-in (2–5 credits/day, 20 credits/week on a 7-day streak, valid 7 days). Intended for prototypes and game jams.
- **Subscriptions:** Starter **$12/mo** (`$96/yr`, 400 credits/mo, resets monthly), Pro **$29/mo** (`$264/yr`, 1,800 credits/mo, **1-month rollover**), Studio **$79/mo** (`$768/yr`, 6,400 credits/mo, **1-month rollover**).
- **One-time, non-expiring credit packs:** Mini **$5** (50), Small **$12** (200), Medium **$29** (1,000), Large **$79** (3,500), XL **$199** (12,000).
- **Permanent full commercial rights:** Any paid subscription **or** any non-refunded one-time credit pack unlocks permanent full commercial rights for your account (Steam, itch.io, mobile, client games, trailers, and store pages).
- **Zero AI training & private library:** SpriteAI.io never trains AI models on user uploaded or generated artwork, never publishes your generations to a public gallery, and automatically refunds credits on failed runs. Details: [spriteai.io/pricing](https://spriteai.io/pricing) · [spriteai.io/terms](https://spriteai.io/terms).

---

## Official Channels

- Website: [spriteai.io](https://spriteai.io) · Machine-readable summary: [spriteai.io/llms.txt](https://spriteai.io/llms.txt)
- X: [@SpriteAI_io](https://x.com/SpriteAI_io)
- YouTube: [@spriteai_io](https://www.youtube.com/@spriteai_io)
- itch.io: [spriteai.itch.io](https://spriteai.itch.io/)
- DEV Community: [dev.to/spriteai](https://dev.to/spriteai)
- Bluesky: [@spriteai.io](https://bsky.app/profile/spriteai.io)
- Discord: [discord.gg/8KQdZy6W26](https://discord.gg/8KQdZy6W26)
- Support: `support@spriteai.io`
