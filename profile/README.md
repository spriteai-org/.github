# SpriteAI.io

**SpriteAI.io** ([spriteai.io](https://spriteai.io)) is a browser-based 2D game art studio and open-source sprite pipeline for indie developers. Generate style-consistent animated sprite sheets, true grid-snapped pixel art, complete RPG Maker MZ/MV sets, autotile tilesets, seamless PBR textures, parallax backgrounds, and 9-slice UI kits—or use our free, offline local tools to fix mixels, validate sheets, slice atlases, and import directly into Godot 4, Unity, Phaser, GameMaker, and Friday Night Funkin'.

[spriteai-org](https://github.com/spriteai-org) is the official GitHub organization for [SpriteAI.io](https://spriteai.io).

## Try a playable CC0 example

[Honeybell Seaside Farm](https://github.com/spriteai-org/free-cc0-pixel-game-kits) opens in Godot 4.3 or newer. Press F5 to watch the farmer walk, then use the arrow keys to take over. The same repository includes Emberforge Outpost and Christmas Village. The kits use AI-generated graphics and sound effects and are released under CC0 1.0.

## Install the [SpriteAI.io skill](https://github.com/spriteai-org/spriteai-skill)

```bash
npx skills add spriteai-org/spriteai-skill
```

The [skills.sh](https://skills.sh/docs) installer supports Claude Code, Codex, Cursor, Windsurf and Antigravity.

For a manual Claude Code installation, clone the repository into your personal skills directory.

```bash
git clone https://github.com/spriteai-org/spriteai-skill ~/.claude/skills/spriteai-skill
```

Then [connect the hosted MCP server](https://github.com/spriteai-org/spriteai-mcp#quick-setup) to use 33 tools from Claude Code, Cursor or Codex. Quote a job, animate a character, add a frame-synced WAV effect and export to your engine.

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
- **[Free sprite sheets](https://spriteai.io/free-sprite-sheets)** — browse 237 entries from three CC0 1.0 game kits, preview animations, listen to 17 WAV effects or download one of six starter packs

---

## Credits, privacy and commercial use

- The $0 Free plan includes 15 welcome credits once, including 5 available before sign-in. Daily check-ins add up to 20 credits per week. Each award lasts seven days.
- A one-time pack of $5 or more permanently unlocks Pro quality, longer animations (12 illustrated or 16 pixel frames) and multi-character Batch. Pack credits never expire and the 10-second Free wait is removed.
- Every plan includes a private workspace by default and permanent, royalty-free commercial rights without attribution. Check [current prices](https://spriteai.io/pricing) and [usage rights](https://spriteai.io/terms).

**[Holiday & Year-End Sale](https://spriteai.io/christmas-sale)** runs through Jan 6, 2027 at 23:59 UTC. The $19 Holiday Pack includes 800 non-expiring credits, limited to one pack per workspace. Starter, Pro and Studio annual plans get an extra 15% off the first year.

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
