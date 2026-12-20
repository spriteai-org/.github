# SpriteAI.io

**SpriteAI.io** ([spriteai.io](https://spriteai.io)) is a browser-based 2D game art studio and open-source sprite pipeline for indie developers. Generate style-consistent animated sprite sheets, true grid-snapped pixel art, complete RPG Maker MZ/MV sets, autotile tilesets, seamless PBR textures, parallax backgrounds, and 9-slice UI kits—or use our free, offline local tools to fix mixels, validate sheets, slice atlases, and import directly into Godot 4, Unity, Phaser, GameMaker, and Friday Night Funkin'.

[spriteai-org](https://github.com/spriteai-org) is the official GitHub organization for [SpriteAI.io](https://spriteai.io).

## Install the [SpriteAI.io skill](https://github.com/spriteai-org/spriteai-skill)

```bash
npx skills add spriteai-org/spriteai-skill
```

The [skills.sh](https://skills.sh/docs) installer supports Claude Code, Codex, Cursor, Windsurf and Antigravity.

For a manual Claude Code installation, clone the repository into your personal skills directory.

```bash
git clone https://github.com/spriteai-org/spriteai-skill ~/.claude/skills/spriteai-skill
```

Then [connect the hosted MCP server](https://github.com/spriteai-org/spriteai-mcp#quick-setup) to quote work, generate assets and export them to your project.

---

## Open-Source Repositories

| Repository | Problem Solved | License |
| --- | --- | --- |
| [`pixel-art-grid-fixer`](https://github.com/spriteai-org/pixel-art-grid-fixer) | Strip fake PNG gray/white checkerboards, auto-detect pixel grid scale, snap blurry AI mixels to a true 1× integer grid, and quantize palettes locally | MIT |
| [`rpg-maker-mz-sprite-sheet-spec`](https://github.com/spriteai-org/rpg-maker-mz-sprite-sheet-spec) | Exact RPG Maker MZ/MV (`$` 3×4 walk, 4×2 face, 9×6 SV battler) & VX Ace grid specs, downloadable blank PNG templates, and a CLI sheet validator | MIT / CC BY 4.0 |
| [`spriteai-unity-importer`](https://github.com/spriteai-org/spriteai-unity-importer) | Zero-dependency Unity C# `ScriptedImporter` (`.unitypackage`) that auto-slices `.spriteai` + `.png` sheets with foot pivots, `Point` filtering, `AnimationClip`s, and `AnimatorController` | MIT |
| [`sprite-sheet-inspector`](https://github.com/spriteai-org/sprite-sheet-inspector) | 100% offline Chrome Side Panel extension to slice sheets, catch foot-baseline animation jitter, unpack GIFs, and export GIF, PNG ZIP, FNF Sparrow XML, Atlas JSON, or Godot 4 `.tres` | MIT |
| [`godot-4-sprite-sheet-starter`](https://github.com/spriteai-org/godot-4-sprite-sheet-starter) | Runnable Godot 4 `AnimatedSprite2D` starter with four sprite packs and a 47-tile blob vs 16-tile dual-grid guide | MIT (code), CC0 1.0 Public Domain (zero attribution) for sprites, CC BY 4.0 for the guide |

---

## Native Engine Export Matrix (SpriteAI.io Web Studio)

| Engine / Format | Native Output | Key Specs |
| --- | --- | --- |
| **Godot 4** | `SpriteFrames` (`.tres`), `.tscn`, `TileSet` autotiles | Nearest-neighbor crisp pixel pipeline, 47-tile blob & 16-tile dual-grid autotile packs |
| **Unity 2D (Built-in & URP)** | `.spriteai` + `.png` + [`.unitypackage` Importer](https://github.com/spriteai-org/spriteai-unity-importer) | Auto-slices sprites, preserves `FilterMode.Point`, per-frame pivots & `AnimatorController` |
| **RPG Maker MZ / MV & VX Ace** | `$` 3×4 walk, 4×2 face, 9×6 SV battler | 48×48 (`144×192 px`), 144×144 (`576×288 px`), 64×64 (`576×384 px`), plus VX Ace `32×32` |
| **Phaser / Web** | TexturePacker atlas JSON + PNG | Load the sheet with `load.atlas` |
| **Aseprite** | Native Aseprite JSON + PNG | Named animation ranges in `meta.frameTags` for `load.aseprite` and compatible importers |
| **GameMaker** | Horizontal strips & frame ZIPs | Locked cell size & transparent background |
| **Friday Night Funkin' / HaxeFlixel** | Sparrow XML + PNG atlas | Animation prefixes & frame rects |

---

## Free Local Browser Utilities (No Account Required)

- **[Pixel Art Editor](https://spriteai.io/pixel-editor)** — browser pixel editor with `.aseprite` import/export, onion skinning, palette lock, and Chromebook support
- **[Sprite Sheet Slicer](https://spriteai.io/sprite-sheet-slicer)** — grid, auto-detect, and atlas slicing with GIF, PNG, Sparrow XML, and Godot `.tres` export
- **[GIF to Sprite Sheet](https://spriteai.io/gif-to-sprite)** — unpack animated GIFs into aligned sprite sheets locally in the browser
- **[Video to Sprite Sheet](https://spriteai.io/video-to-sprite-sheet)** — convert local MP4/WebM clips into sprite frames without uploading to a server
- **[Free sprite sheets](https://spriteai.io/free-sprite-sheets)** — six pixel art and illustrated character packs released under CC0 1.0 Public Domain (zero attribution)

---

## Pricing, Commercial Rights & Privacy Facts

- The $0 Free plan includes permanent royalty-free commercial game rights (no attribution required) and a private workspace by default. These rights apply worldwide on every plan. Free accounts get 30 welcome credits, 20 credits per month and a daily check-in bonus (20 credits per week). No card is required.
- **Subscriptions:** Starter **$12/mo** (`$96/yr`, 400 credits/mo, resets monthly), Pro **$29/mo** (`$264/yr`, 1,800 credits/mo, **1-month rollover**), Studio **$79/mo** (`$768/yr`, 6,400 credits/mo, **1-month rollover**).
- **One-time, non-expiring credit packs:** Mini **$5** (50), Small **$12** (200), Medium **$29** (1,000), Large **$79** (3,500), XL **$199** (12,000).
- Multi-character Batch requires a paid subscription or a one-time credit pack ($5 or more). Either purchase also skips the 10-second free wait.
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
